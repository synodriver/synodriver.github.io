---
date: '2026-05-02T03:11:51+08:00'
lastmod: '2026-12-29T14:44:40+08:00'
draft: false
title: 'Hypercorn ASGI服务器架构与设计思路'
author: 'synodriver'
tags: ["python", "asgi", "hypercorn", "nonecorn"]
---

# Hypercorn ASGI 服务器架构与设计思路（Nonecorn 版）

一个 gRPC 客户端还在上传请求体，服务端检查完请求头就发现它没有权限，直接返回了 `grpc-status: 7`。这时 ASGI 应用已经退出，客户端也收到了完整响应。接下来，如果客户端继续上传，服务端还要给这条 HTTP/2 流发 `WINDOW_UPDATE` 吗？

**在 Nonecorn 里要继续补充窗口，直到客户端结束上传、流被重置或连接关闭。** 这个例子里，应用退出、响应结束、请求体传完是三件可以先后发生的事。把它们当成同一件事，客户端就可能在发完 65,535 字节后卡住。

本文以 [Nonecorn](https://github.com/nonebot/nonecorn) 的 `nonecorn_dev` 分支、提交 `242f5d2` 为准。Nonecorn 是 Hypercorn 的一个 fork，发行包名是 `nonecorn`，Python 导入路径和命令行入口仍然叫 `hypercorn`。下文的源码路径都相对于 `src/hypercorn/`。当前版本要求 Python 3.13 及以上，`pyproject.toml` 中的最低协议库版本为 `h11 0.16.0` 和 `h2 4.4.1`。文中的 trailers、WebSocket 扩展和 Gunicorn worker 以这个分支的实现为准。

## 1. 顶层架构概览

看源码可以从两个问题入手。谁创建监听套接字？收到的数据又交给谁解析？

```text
独立启动     __main__.py → run.py → asyncio_worker / uvloop_worker / trio_worker
嵌入应用     hypercorn.asyncio.serve() / hypercorn.trio.serve()
Gunicorn     master → workers.py → 对应运行时的 serve()
                                      │
                         asyncio / Trio 的 worker_serve()
                                      │
                 ┌────────────────────┴─────────────────┐
                 TCP                                    UDP
                 TCPServer                              UDPServer
                 ProtocolWrapper                        QuicProtocol
                 H11Protocol / H2Protocol               H3Protocol
                 └────────────────────┬─────────────────┘
                            HTTPStream / WSStream
                                      │
                            ASGIWrapper / WSGIWrapper
                                      │
                                    应用
```

上图的 UDP 路径需要安装 `aioquic` 并单独配置 QUIC 监听。当前 Gunicorn worker 只接收 Gunicorn 交给它的流式套接字。`ProtocolWrapper` 也只出现在 TCP 路径上，QUIC 有自己的连接管理和协议协商。

还有一个容易混淆的细节。一个 TCP 连接对应一个 `TCPServer`，一个 HTTP 请求对应一次 ASGI 应用调用。HTTP/1.1 可以在同一连接上先后处理多个请求，HTTP/2 可以同时处理多条流。WebSocket 则让一次应用调用持续到会话结束。

## 2. 核心模块详解

### 2.1 Config 与配置入口

独立启动时，`__main__.py` 先调用 `_load_config()`，再把显式传入的命令行参数写入 `Config`。`--config` 的普通路径按 TOML 读取，`file:` 指向 Python 文件，`python:` 指向可导入的 Python 对象。代码里也可以直接用 `Config.from_mapping()`。

```python
from hypercorn.config import Config

config = Config.from_mapping(
    bind=["127.0.0.1:8000"],
    keep_alive_timeout=5,
    keep_alive_max_requests=1000,
    h2_initial_window_size=65535,
    h2_max_concurrent_streams=100,
    max_app_queue_size=10,
)
```

下面几个限制经常会一起出现。调参前，先分清它们各自管的是进程、连接，还是一条流。

| 配置 | 作用范围 | 什么时候生效 |
|---|---|---|
| `max_requests`、`max_requests_jitter` | 一个 worker | 启动时给请求数上限加上一次随机偏移，达到阈值后请求退出 |
| `keep_alive_max_requests` | 一条连接 | 限制这条连接累计接受的请求数 |
| `h2_max_concurrent_streams` | 一个 HTTP/2 连接方向 | 限制对端同时打开的流数 |
| `h2_initial_window_size` | 每条 HTTP/2 流 | 控制客户端起初能向服务端发送多少流控字节 |
| `max_app_queue_size` | 一次应用调用 | 限制等待应用接收的消息数，单位是条 |

`Config` 在赋值时检查 HTTP/2 参数。例如 `h2_max_inbound_frame_size` 的范围是 16,384 到 16,777,215，`h2_initial_window_size` 的范围是 0 到 2³¹−1。前者写成 8192 会在加载配置时报错。

`create_sockets()` 把监听套接字分为三组。配置了证书和私钥时，`bind` 监听 TLS，`insecure_bind` 额外监听明文，`quic_bind` 创建 UDP 套接字。未启用 TLS 时，`bind` 用于明文，QUIC 列表为空。`create_ssl_context()` 设置 TLS 最低版本、证书和 ALPN，`response_headers()` 则按配置添加 Date、Server 和 Alt-Svc。

### 2.2 多进程管理（run.py）

独立启动时，`run()` 根据 `worker_class` 选出入口，先创建套接字，再决定是否启动子进程。

```text
run(config)
  ├─ workers = 0  → 在当前进程调用 worker_func，不支持 use_reloader
  └─ workers > 0  → multiprocessing.get_context("spawn")
                     ├─ _populate() 将配置、套接字和 shutdown_event 传给子进程
                     ├─ 等待进程退出，按需检查文件修改时间
                     └─ _join_exited() 回收进程，决定补充 worker 或退出
```

主进程通过共享的 `shutdown_event` 通知子进程退出。支持 `SIGHUP` 的平台可以触发重载，`use_reloader` 则通过 `files_to_watch()` 和 `check_for_updates()` 检查文件变化。

如果已经在自己的事件循环里调用 `await serve(app, config)`，就跳过了这段进程管理逻辑。此时把 `config.workers` 改成 4，并不会多出三个进程。用 Gunicorn 时，进程数量由 Gunicorn master 管理。

### 2.3 Worker 层与两种异步运行时

`asyncio/run.py` 和 `trio/run.py` 都有一个 `worker_serve()`。以 asyncio 为例，下面是省略异常处理后的调用顺序。

```text
worker_serve()
  ├─ 启动 lifespan.handle_lifespan()，等待 startup
  ├─ _create_servers() 创建 TCP 监听和可选的 UDP transport
  ├─ 等待 shutdown_trigger 或 context.terminate
  ├─ 设置 context.terminated，停止接受新连接，等待连接任务收尾
  └─ 关闭 UDP transport，执行 lifespan shutdown
```

这里的 `terminate` 和 `terminated` 很容易看反。`WorkerContext.mark_request()` 达到请求数阈值时设置前者，向 worker 请求关停。worker 开始关停时设置后者，连接和协议层据此停止接收新工作。此时仍可能有响应在传输。

| 协议层使用的接口 | asyncio 后端 | Trio 后端 |
|---|---|---|
| `EventWrapper` | 封装 `asyncio.Event` | 封装 `trio.Event`，清除时换一个新事件 |
| `TaskGroup` | `asyncio.TaskGroup` | Trio nursery |
| `SingleTask` | `AsyncioSingleTask` | `TrioSingleTask` |
| 应用接收队列 | `asyncio.Queue` | Trio memory channel |

独立启动的 asyncio worker 使用 `asyncio.Runner`，默认安装 `asyncio.eager_task_factory`。uvloop worker 改用 `uvloop.new_event_loop`，Python 3.14 之前会关闭 eager 调度。直接调用 `serve()` 时，事件循环由调用方准备。

这个差别能影响程序的正确性。启用 eager 调度后，`create_task()` 可以在返回前就开始执行协程。若应用发完一条很短的响应便返回，创建应用的函数甚至还没拿到它的 `app_put` 回调。第 4 节会再遇到这个时序。

### 2.4 服务器层与网络读写

#### TCPServer

`TCPServer.run()` 读取对端地址和 TLS 信息，建立连接自己的任务组，再创建 `ProtocolWrapper`。以 asyncio 为例，读取和写入分别走以下路径。

```text
reader.read() → RawData → protocol.handle()
protocol_send(RawData) → send_lock → writer.write() → writer.drain()
```

读到 EOF 时，读取循环把 `RawData(b"")` 交给协议层。读超时、连接错误等异常走 `Closed()`。服务端主动关闭空闲连接时会发送 `Closed(graceful=True)`，让 HTTP/2 有机会在关闭传输前写出 GOAWAY。

`read_timeout` 限制一次读操作的等待时间。`keep_alive_timeout` 由空闲计时任务管理，协议层用 `Updated(idle=...)` 控制计时器。大文件传输还可以走 `ZeroCopySend`，具体取决于协议版本、是否启用 TLS 和事件循环的 `sendfile` 能力。

#### UDPServer

asyncio 的 `UDPServer` 实现了 `asyncio.DatagramProtocol`。`datagram_received()` 将数据和来源地址一起放入容量为 10 的 `protocol_queue`，队列已满时丢弃该数据报。`run()` 再逐个取出并交给 `QuicProtocol`。这个队列与每个应用的 `max_app_queue_size` 各自独立。

### 2.5 Protocol 层与协议状态机

#### TCP 上如何选择 HTTP/1 和 HTTP/2

TLS 握手协商出 `h2` 时，`ProtocolWrapper` 直接创建 `H2Protocol`。其他情况下先进入 `H11Protocol`。明文连接还可以在 `_check_protocol()` 中切换协议。

| `http2_cleartext` | 直接发送 HTTP/2 连接前言 | 从 HTTP/1.1 Upgrade |
|---|---|---|
| `both`（默认） | 支持 | 支持 |
| `prior-knowledge` | 支持 | 普通 HTTP/1.x 请求会收到 400 |
| `upgrade` | 前言会收到 400 | 支持 |
| `off` | 前言会收到 400 | 继续按 HTTP/1.x 处理 |

Prior Knowledge 客户端已经决定使用 HTTP/2，开头就是 `PRI * HTTP/2.0`。h11 解析出这行后，Nonecorn 的 `H11Protocol` 抛出 `H2ProtocolAssumedError`。`ProtocolWrapper` 接住它，把前言和已读到的后续字节一起交给 h2。

旧式 h2c Upgrade 需要 `Upgrade: h2c`、一个 `HTTP2-Settings` 头，以及 `Connection` 中的 `Upgrade` 和 `HTTP2-Settings` 两个 token。当前分支只升级没有请求体的请求，`Content-Length: 00` 也算零。有 `Transfer-Encoding` 或非零长度时，继续走 HTTP/1.1。升级成功后服务端返回 101，原请求成为 HTTP/2 的流 1。

[RFC 9113 §3](https://www.rfc-editor.org/rfc/rfc9113.html#section-3) 已弃用旧式 h2c Upgrade。这里保留它是为了兼容已有客户端。

#### H11Protocol 如何复用连接

```text
h11.Request       → 创建 HTTPStream 或进入 WebSocket 握手
h11.Data          → Body
h11.EndOfMessage  → EndBody，可带请求尾部字段
h11.PAUSED        → 等待 can_read
```

假设请求 A 的响应已经发完，但 ASGI 应用还在写审计日志。与此同时，客户端已经把请求 B 发到了同一条连接。只要 h11 的收发两端都进入 `DONE`，且服务端允许复用，`_maybe_recycle()` 就能调用 `start_next_cycle()`，递增内部的 `stream_id`，开始处理 B。

等 A 最终返回，它还会发出一个 `StreamClosed`。`stream_send()` 对比事件和当前请求的编号，丢弃这条迟到的通知。这里的编号只在服务器内部使用，HTTP/1.1 的报文里没有流 ID。

另一种情况是 HTTP/1.0 响应没有 `Content-Length`，客户端要靠 EOF 确认响应结束。h11 的发送端进入 `MUST_CLOSE` 时就应关闭连接。尤其是提前返回 413 时，客户端可能已经停止上传，继续等剩余请求体会让双方互相等待。

#### H2Protocol 如何避免一条流卡住整条连接

HTTP/2 可以把不同流的帧交错放进同一个 TCP 字节流。假设流 1 正在双向传输，流 3 是一个普通 GET。服务端暂时没有流 1 的发送额度，而流 1 的应用接收队列也满了。如果连接读取协程在这里等待入队，会出现这样的循环。

```text
应用等 send() 完成，暂时不调用 receive()
  → 应用队列已满，连接读取协程等待入队
  → 读取协程读不到客户端发来的 WINDOW_UPDATE
  → 发送窗口无法恢复，应用继续等 send()
```

此时即使客户端已经把 `WINDOW_UPDATE` 发到服务器，流 3 也可能超时。要打破这个循环，发送和接收两边都得处理。

**发送方向。** 每条流有独立的 `StreamBuffer`。应用提交的正文先进入缓冲区，独立的 `send_task()` 从 `priority.PriorityTree` 取出可以发送的流，`_send_data()` 再决定本次能取多少字节。下面是等价的计算。

```python
def chunk_size(connection, stream_id):
    credit = connection.local_flow_control_window(stream_id)
    return max(0, min(credit, connection.max_outbound_frame_size))
```

`local_flow_control_window()` 已经考虑了连接和流两级窗口。没有可发送的数据且尚未结束时，这条流会暂时退出调度。窗口更新或新数据到来时再唤醒。普通发送达到 32 KiB 高水位后会等待，降到 16 KiB 以下才恢复。单次 `push()` 先追加数据再检查水位，所以 32 KiB 并非内存硬上限。

**接收方向。** `_queue_input()` 把数据按流排队，`_deliver_input()` 再依次把它们交给对应的 Stream。每条流同一时间只有一个投递任务。即使某个应用的队列满了，连接读取协程仍然能处理其他流、窗口更新和重置帧。

```text
连接读取协程
  ├─ DATA(1) → 流 1 待投递队列 → HTTPStream.handle() → 应用队列（可能已满）
  ├─ HEADERS(3) → 创建流 3，启动另一个应用调用
  └─ WINDOW_UPDATE(1) → 唤醒发送任务 → 流 1 可以继续发送
```

将等待移到另一条协程还不够。如果接收方一拿到数据就把所有额度补回，慢应用的待投递队列会持续增长。Nonecorn 将两种额度分开记账。

| 额度 | 何时记入可返还的字节数 | 目的 |
|---|---|---|
| `_connection_credit` | 连接收到 DATA 时，计入包含填充的流控长度 | 给其他流留下上传机会 |
| `_stream_credit[stream_id]` | 正文交给 Stream 处理后，或提前响应后丢弃时 | 让慢应用的积压受该流窗口约束 |

两者通过 h2 的公开接口 `increment_flow_control_window()` 分批返还。对于普通 HTTP，投递完成通常意味着消息已进入应用队列，业务代码可能尚未调用 `receive()`。填充字节不需要占用应用队列。收到 `RST_STREAM` 或连接关闭时，还要释放发送缓冲区，唤醒等待高水位、排空和最终帧发送的协程。

**初始窗口为零时会怎样？** HTTP/2 的默认流窗口是 65,535 字节。假设服务端配置了 `h2_initial_window_size = 0`，而客户端在看到 SETTINGS 前已经发满默认窗口。

1. 服务端在第一帧 SETTINGS 中公布零窗口，等客户端确认后才让 h2 应用这次缩减。
2. 假设此时数据还没投递，窗口会降到 −65,535。服务端为仍在上传的流发放首笔 65,535 字节额度，余额刚好回到 0。
3. 随着早到的数据投递完成，服务端继续按已处理字节补充流窗口。客户端这才有额度上传余下的请求体。

这个场景很适合区分**初始授权**和**已处理数据的返还**。只做第二步，应用读完了数据，客户端也可能永远等不到下一批额度。

#### H2Protocol 达到连接请求上限时做什么

`keep_alive_max_requests` 统计客户端发起的请求，包括 h2c 升级的流 1。服务端推送使用偶数流 ID，不消耗这个计数。设为 0 时仍允许第一个请求，随后停止复用。

以请求上限为 1、客户端连续发出流 1 和流 3 为例。

```text
客户端                                        服务端
HEADERS(1)  ───────────────────────────────→ 接受流 1，达到上限
            ←─────────────────────────────── SETTINGS(MAX_CONCURRENT_STREAMS=0)
HEADERS(3)  ───────────────────────────────→ 已在途，尚未交给应用
            ←─────────────────────────────── RST_STREAM(3, REFUSED_STREAM)
            ←─────────────────────────────── 流 1 的响应及 END_STREAM
            ←─────────────────────────────── GOAWAY(last_stream_id=1)
```

这里假设客户端已经确认了首次 SETTINGS，而且流 1 仍在处理。服务端会等首次确认后再公布零并发上限，避免 h2 把第一次 ACK 误用于第二次设置。收到通知前就已发出的超额请求，由 `_draining` 分支拒绝。根据 [RFC 9113 §8.7](https://www.rfc-editor.org/rfc/rfc9113.html#section-8.7)，只有能保证请求没有交给应用处理时，才能用 `REFUSED_STREAM` 告诉客户端可以安全重试。

`H2Protocol.idle` 要求 `streams` 和 `stream_buffers` 都为空。应用可能已经结束，WebSocket 的 Close 回帧或 HTTP 的 trailers 却还在发送缓冲区里。等两者都清空，服务端再发 GOAWAY，并关闭连接。

[RFC 9113 §6.5.2](https://www.rfc-editor.org/rfc/rfc9113.html#section-6.5.2) 建议只在短时间内将并发上限设为零。如果连接上有长时间运行的 WebSocket 或 SSE，仅达到请求数上限并不会强制结束它们。worker 关停时还会用到第 3 节的 `graceful_timeout`。

#### QuicProtocol 与 H3Protocol

一个 UDP 套接字可以承载多个 QUIC 连接。`QuicProtocol.connections` 以 Connection ID 为键，同一连接可以对应多个 ID。收到 `ConnectionIdIssued` 和 `ConnectionIdRetired` 时更新映射，每个连接用一个可重启的定时任务处理 QUIC 的下一次超时。

协议协商完成后，`ProtocolNegotiated` 触发 `H3Protocol` 的创建。它将 aioquic 的 `HeadersReceived`、`DataReceived` 转成 Stream 事件，发送时调用 `H3Connection.send_headers()` 或 `send_data()`。流量控制交给 QUIC，HTTP/3 路径没有再复制 HTTP/2 的 `StreamBuffer` 和优先级树。

Nonecorn 保留了 HTTP/2 和 HTTP/3 两条 Server Push 路径。`PUSH_VERSIONS = {"2", "3"}` 决定哪些 scope 会声明扩展。实际推送还依赖客户端及底层库，特别是 aioquic 1.8 起已不再执行 HTTP/3 推送。应用不能把扩展的存在当作资源一定送达的保证。

### 2.6 Stream 层与 ASGI 消息

#### HTTPStream 的状态

`HTTPStream.handle(Request)` 组装 `scope`，浅拷贝 `state`，再通过 `task_group.spawn_app()` 启动应用。请求数据沿 `app_put` 进入应用接收队列，应用调用 `send()` 则会进入 `HTTPStream.app_send()`。

```text
普通响应        OPEN → REQUEST → RESPONSE → CLOSED
带尾部字段      OPEN → REQUEST → RESPONSE → TRAILERS → CLOSED
trailers-only   OPEN → REQUEST → TRAILERS → CLOSED
```

`http.response.start` 会立即发出 `Response`。在 `RESPONSE` 和 `TRAILERS` 状态，应用仍可以收到请求体。HTTPStream 的最后一个响应事件由 `_send_closed()` 发送，它先把状态设为 `CLOSED`，因为发送过程中可能再次收到关闭事件。随后通知应用 `http.disconnect` 并记录访问日志。应用函数返回时，`app_send(None)` 才负责释放仍然存在的流。

这里的 `http.disconnect` 表示这次 ASGI 调用已经没有更多请求数据可读。客户端完全可能还在用同一条 TCP 连接发送下一个 HTTP 请求。

#### 普通 trailers 和 gRPC trailers-only

有些字段只有在正文结束时才能确定，比如流式传输的最终状态。下面这个函数演示常规 ASGI trailers 的发送顺序，假设客户端已经声明 `TE: trailers`，并且 `scope["extensions"]` 包含 `http.response.trailers`。

```python
async def send_result(send):
    await send({
        "type": "http.response.start",
        "status": 200,
        "headers": [(b"trailer", b"x-row-count")],
        "trailers": True,
    })
    await send({"type": "http.response.body", "body": b"alice\nbob\n"})
    await send({
        "type": "http.response.trailers",
        "headers": [(b"x-row-count", b"2")],
    })
```

第一条消息里的 `trailers=True` 告诉服务器，正文结束后还要等尾部字段。应用可以用 `more_trailers=True` 分多次提交。`_send_trailers()` 会把它们合成一个字段块。HTTP/1.1 通过 h11 的 `EndOfMessage(headers=...)` 发送，要求响应使用能承载 trailers 的分块编码。HTTP/2 要等正文 DATA 发完，再用最后一组 HEADERS 携带 `END_STREAM`。

Nonecorn 还保留了两种扩展用法。可以把尾部字段放进最后一条 `http.response.body` 的 `headers`，也可以在 HTTP/2 或 HTTP/3 上直接以 `http.response.trailers` 开始并结束响应。后者就是开头的 gRPC 例子。

```python
async def deny_rpc(send):
    await send({
        "type": "http.response.trailers",
        "headers": [
            (b"content-type", b"application/grpc"),
            (b"grpc-status", b"7"),
        ],
    })
```

这条快捷路径要求请求中有 `TE: trailers`。当前实现按大小写不敏感的方式匹配字段名和值。普通 trailers 在客户端未声明接受时会省略尾部字段，直接走 trailers-only 则会抛出 `UnexpectedMessageError`。移植应用时要注意，ASGI 服务器声明了 `http.response.trailers` 也未必支持这个快捷路径。

在 HTTP/2 上，两种情况对应的帧序列如下。

```text
常规响应       HEADERS(:status=200)
               DATA(...)
               HEADERS(x-row-count=2, END_STREAM)

gRPC 提前拒绝  HEADERS(:status=200, content-type=application/grpc,
                       grpc-status=7, END_STREAM)
```

第二种情况只有一组响应头。HTTP 层的状态是 200，RPC 层的状态是 `PERMISSION_DENIED`。可以对照 [gRPC over HTTP/2 的响应定义](https://github.com/grpc/grpc/blob/master/doc/PROTOCOL-HTTP2.md) 看trailers-only 响应和带正文的响应在协议上有什么区别。

#### 其他 HTTP 扩展

| `scope["extensions"]` 中的键 | 当前分支的行为 |
|---|---|
| `http.response.trailers` | HTTP scope 均声明，实际发送受协议和请求头约束 |
| `http.response.push` | HTTP/2、HTTP/3，实际执行还取决于对端和底层库 |
| `http.response.early_hint` | HTTP/2、HTTP/3，可以发送 103 响应 |
| `http.response.pathsend` | 可用时走零拷贝路径，否则按 64 KiB 分块读文件 |
| `http.response.zerocopysend` | HTTP/1.x 明文连接且 `context.can_sendfile()` 返回真 |
| `tls` | HTTPS 且连接提供了 TLS 信息 |

#### WSStream 的关闭握手

HTTP/1.1 通过 GET 和 Upgrade 握手，接受时返回 101。`H11WSConnection` 把已读到的剩余字节和后续数据透传给 `WSStream`。HTTP/2 和 HTTP/3 使用带 `:protocol = websocket` 的扩展 CONNECT，接受时返回 200。普通 CONNECT 不会被当作 WebSocket，当前 HTTP/2 路径重置流，HTTP/3 路径返回 501。

```text
OPEN → HANDSHAKE ─┬→ CONNECTED → CLOSING → CLOSED
                  │       └─ 对端先发 Close → CLOSED
                  └→ RESPONSE → CLOSED
```

应用接受握手后，`wsproto` 解析帧，`WebsocketBuffer` 把分片拼成完整消息再交给应用。发送时，`websocket.multiframe` 扩展允许用 `message_finished=False` 继续同一条消息。应用还可以在握手阶段通过 `websocket.http.response` 返回 HTTP 拒绝响应，Nonecorn 也支持为拒绝响应附带 trailers。

`handle_ws_ping=True` 时服务端自动回复 Pong。关闭自动处理后，应用可以接收 `websocket.ping` 和 `websocket.pong`，也可以主动发送这两种消息。HTTP/2 发送缓冲区达到高水位时，自动 Pong 可以直接排队。只有缓冲区末尾尚未开始发送的完整自动 Pong 才允许被更新的回复替换，依据是 [RFC 6455 §5.5.3](https://www.rfc-editor.org/rfc/rfc6455.html#section-5.5.3)。应用主动发送的 Ping 和 Pong 仍然遵守背压。

服务端主动发 Close 时进入 `CLOSING`，仍会处理对端的关闭回帧。对端先发 Close 时，可以用 `EndData` 把回帧交给发送任务，应用无需等到窗口恢复才能收到断开通知。如果 HTTP/2 对端直接发了 `END_STREAM`，没有 WebSocket Close 帧，应用会收到关闭码 1006。这个码只用于本地报告异常断开。

#### 应用队列已满时，断开通知怎么送达？

如果应用正在等发送完成，接收队列又满了，往队尾再塞一条断开消息也可能被阻塞。两个后端的 `TaskGroup.spawn_app()` 都会单独保存断开事件。HTTP 提前响应时可以丢弃未读的上传数据。WebSocket 则先让应用取完已入队的消息，再返回 `websocket.disconnect`。断开后反复调用 `receive()` 仍会让出调度，避免一个轮询的应用占住整个 worker。

### 2.7 Lifespan 与应用状态

每个 worker 有自己的 Lifespan 任务和状态字典。worker 等待 `lifespan.startup.complete` 后才开始提供服务。应用明确发出 `lifespan.startup.failed` 时，错误会向外传播，Gunicorn worker 也不会把自己标记为启动成功。

如果应用在启动阶段抛出普通异常，Lifespan 实现有一条兼容路径，可以记录警告后继续运行。这和应用主动报告启动失败的处理不同。需要阻止服务启动时，应明确发送失败消息。

应用可以把连接池放在 Lifespan 的 `state` 中。每个请求获得字典的浅拷贝，所以给某次请求的 `scope["state"]` 增加键不会污染下个请求，字典中原有的连接池对象仍然共享。不同 worker 进程各自初始化资源。

### 2.8 两层内部事件

读源码时经常会看到三个名字相近的事件。`EndBody` 结束一次正文，`StreamClosed` 释放一条流对应的应用资源，`Closed` 作用于整条连接。用错其中一个，就可能把别的请求一起关掉。

| 定义位置 | 事件 | 传递的信息 |
|---|---|---|
| `events.py` | `RawData`、`ZeroCopySend` | 原始字节及可选地址，或文件发送请求 |
| `events.py` | `Updated`、`Closed` | 空闲状态变化、连接关闭以及是否允许优雅收尾 |
| `protocol/events.py` | `Request`、`Response`、`InformationalResponse` | 请求头、响应头、临时响应 |
| `protocol/events.py` | `Body`、`EndBody`、`TrailerHeadersSend` | 请求或响应正文、正文结束和尾部字段 |
| `protocol/events.py` | `Data`、`EndData` | WebSocket 字节、可选的最后一帧和等待发送策略 |
| `protocol/events.py` | `ZeroCopySend`、`StreamClosed` | 指定流的文件发送请求和流关闭通知 |

### 2.9 App 封装层

`ASGIWrapper` 把 `scope`、`receive` 和 `send` 交给应用。`WSGIWrapper` 则先读取完整请求体，检查 `wsgi_max_body_size`，再构造 `environ`。asyncio 通过 `run_in_executor` 运行同步应用，Trio 通过 `trio.to_thread.run_sync` 完成同一件事。

这对大文件上传有实际影响。ASGI 应用可以边收边处理，当前 WSGI 适配器会先在内存中收齐请求体，超过限制时返回 400。即使 HTTP/2 流控配置相同，两条路径的内存使用也可能相差很大。

### 2.10 中间件

| 中间件 | 功能 |
|---|---|
| `DispatcherMiddleware` | 按路径前缀分发到不同应用，默认导出 asyncio 实现 |
| `HTTPToHTTPSRedirectMiddleware` | 将 HTTP 请求以 307 重定向到 HTTPS，也处理 WebSocket 握手 |
| `ProxyFixMiddleware` | 按配置从可信代理传递的头部还原客户端地址、协议和主机名 |
| `AsyncioWSGIMiddleware`、`TrioWSGIMiddleware` | 在相应的异步运行时中调用 WSGI 应用 |

### 2.11 Gunicorn Worker 集成

在 Debian 等 POSIX 系统上，可以让 Gunicorn 管理进程，Nonecorn 负责每个连接的协议处理。假设 `app.py` 中有一个名为 `app` 的 ASGI 应用，下面是一个配置示例。

```python
# gunicorn.conf.py
bind = "127.0.0.1:8000"
workers = 2
worker_class = "hypercorn.workers.HypercornAsyncioWorker"

keepalive = 5
graceful_timeout = 30
read_timeout = 12
include_server_header = False
h2_max_concurrent_streams = 64
```

```bash
gunicorn -c gunicorn.conf.py app:app
```

换运行时时，将 `worker_class` 设为 `hypercorn.workers.HypercornUvloopWorker` 或 `hypercorn.workers.HypercornTrioWorker`，并安装对应的依赖。三个类共用 `workers.py` 中的配置转换和套接字接管逻辑。

Gunicorn master 执行 bind、管理 worker 数量和进程生命周期。`transfer_sock()` 按 TLS 状态把监听套接字交给 Nonecorn，`quic_sockets` 当前为空。因此，在这份 Gunicorn 配置里加上 `quic_bind` 并不能开启 HTTP/3。

worker 调用对应运行时的 `serve()`，并运行 `notify()` 心跳。Gunicorn 的 `timeout` 用来发现长时间不报告心跳的 worker，Nonecorn 的 `read_timeout` 限制一次网络读取的等待时间。调高前者不会改变后者。

#### 同一用途有两个配置名，哪个生效？

看 `_worker_config()` 的赋值顺序就能回答。它先读取 Gunicorn 解析好的设置并做名称映射，再用 `_EXTRA_SETTINGS` 中非 `None` 的值覆盖，最后应用 worker 类的 `CONFIG_KWARGS`。内置的三个 worker 用最后一步指定运行时。

| Gunicorn 配置名 | Nonecorn 中的字段 | 两边都设置时 |
|---|---|---|
| `keepalive` | `keep_alive_timeout` | worker 配置入口只读取 `keepalive` |
| `http2_max_concurrent_streams` | `h2_max_concurrent_streams` | 后者优先 |
| `http2_initial_window_size` | `h2_initial_window_size` | 后者优先 |
| `http2_max_frame_size` | `h2_max_inbound_frame_size` | 后者优先 |
| `http2_max_header_list_size` | `h2_max_header_list_size` | 后者优先，Gunicorn 的 0 会先映射为 2³²−1 |
| `cert_reqs` | `verify_mode` | 后者优先 |
| `http_protocols` | `alpn_protocols` | 后者可覆盖 TLS 的 ALPN 列表，明文 HTTP/2 还要单独判断 |

例如，Gunicorn 已经把 `http2_max_concurrent_streams` 解析为 100，上面的配置文件又设置了 `h2_max_concurrent_streams = 64`，最终生效的是 64。即使 100 来自 Gunicorn 命令行，跨名称映射时也是这个结果。实际部署时，同一用途最好只选一个名字。

明文 HTTP/2 还要区分默认值和显式选择。在支持相应选项的 Gunicorn 版本上，如果没有显式指定协议，worker 保留 Nonecorn 默认的 `["h2", "http/1.1"]` 和 `http2_cleartext = "both"`。显式选择 `http_protocols = "h1"` 会关闭 h2c。显式开启 Gunicorn 的明文 HTTP/2 时，worker 还会调用 Gunicorn 的 `peer_trusted_for_h2c()` 检查对端。

#### 为什么配置文件能用，命令行却可能不认识参数？

Gunicorn 可能在导入 `-k` 指定的 worker 之前就创建好了参数解析器。对于 `read_timeout`、`include_server_header` 之类的扩展设置，`_config_file()` 可以从 Gunicorn 已经加载的 Python 模块里取值，避免在每个 worker 中重复执行配置文件。即使后来发生了 `chdir`，也会核对原配置文件的位置。

需要在命令行直接使用扩展参数时，可以让 `hypercorn.workers` 先注册选项，再进入 Gunicorn 的命令行入口。

```bash
python -m hypercorn.workers -k hypercorn.workers.HypercornAsyncioWorker --read-timeout 12 --no-include-server-header app:app
```

只有注册过、映射过或单独处理过的选项才会传入 Nonecorn 的协议配置。比如 Gunicorn 的 `limit_request_line` 由它自己的 HTTP 解析器使用，当前 worker 没有把它转成 h11 的限制。排查配置时，可以顺着 `_ALIASES`、`_EXTRA_SETTINGS` 和 `_worker_config()` 查到最终取值。

## 3. 关停时，谁还在等谁？

可以用一个发送 SSE 的应用来理解 `graceful_timeout`。假设浏览器一直保持连接，却停止读取数据。服务器写满了 TCP 缓冲区，应用就可能停在 `await send(...)`。此时只关闭监听套接字，已经建立的连接仍然存在。

1. 收到关停信号或 worker 达到请求数上限，`worker_serve()` 设置 `context.terminated`，停止接受新连接。
2. 空闲连接开始关闭。HTTP/2 对已接受的流继续发送数据，拒绝新请求。没有活动流和待发缓冲时，发送带有最后处理流 ID 的 GOAWAY。
3. 到达 `graceful_timeout` 后，asyncio 取消相关任务，并对仍登记的客户端执行 `writer.transport.abort()`，解除阻塞的写入。Trio 给连接任务所在的 nursery 设置截止时间，写入被取消时强制关闭该连接，避免继续使用可能只写了一半的帧。
4. asyncio 在连接任务收尾后关闭共享的 QUIC transport。随后执行 Lifespan shutdown，应用清理另受 `shutdown_timeout` 约束。

所以，客户端不主动关 WebSocket，服务端也有办法结束这条连接。代价是截止时间到了仍未发完的内容可能丢失。`graceful_timeout` 约束的是连接收尾阶段，不能据此推算整个进程一定会在相同秒数内退出。使用 Gunicorn 时还要考虑 master 对 worker 的退出期限。

## 4. 从一次请求追到最后一帧

先看最常见的 HTTP/1.1 GET。假设请求没有正文，应用返回一段文本。

```text
TCPServer._read_data()
  → ProtocolWrapper.handle(RawData)
  → H11Protocol._handle_events()
  → HTTPStream.handle(Request) → spawn_app()
  → HTTPStream.handle(EndBody) → receive() 得到 more_body=False

应用 send(http.response.start)
  → HTTPStream.app_send() → H11Protocol.stream_send(Response)
  → h11.Response → RawData → TCPServer.protocol_send()

应用 send(http.response.body)
  → Body → h11.Data → EndBody → h11.EndOfMessage
  → 请求和响应都结束时，连接可以进入下一轮
```

现在回到开头的 gRPC 请求。让应用收到 HTTP/2 请求头后立即调用 `await deny_rpc(send)` 并返回，观察流 1 的三个时刻。

| 时刻 | ASGI 应用 | HTTP/2 发送方向 | HTTP/2 接收方向 |
|---|---|---|---|
| 收到请求头 | 启动调用 | 可以响应 | 还可以接收 DATA |
| 发出 trailers-only 并返回 | 应用已退出 | HEADERS 带 `END_STREAM`，发送结束 | 继续处理尚未结束的上传并返还流额度 |
| 客户端发出 `END_STREAM` 或重置 | 无需再次调用应用 | 已结束 | 清理剩余的流控记录 |

在 eager 调度下，前两行可以在一次 `_create_stream()` 调用中完成。所以 `H2Protocol` 在启动应用前就记录 `_last_request_id`，并为尚未结束的上传初始化 `_stream_credit`。即使 `streams[1]` 已经被移除，协议层仍能处理剩余 DATA。等客户端结束上传、重置流或连接关闭，再清理额度记录。

这也解释了为什么只看响应是否为 200 很容易漏掉这个问题。请求很小时，一次窗口就够用了。把上传量提高到超过一个窗口，才能看到第二批数据有没有机会发出去。

## 5. 与 Uvicorn 的对比

在 Gunicorn 命令行中，`-k` 选择了具体的 worker，也就选择了后续处理 HTTP 的代码。把 Uvicorn 放到 Gunicorn 下运行，并不会自动为它增加 HTTP/2 解析能力。

| 关注点 | 本文的 Nonecorn | Uvicorn 常见部署 |
|---|---|---|
| 事件循环 | asyncio、uvloop、Trio | asyncio、uvloop |
| HTTP 解析 | h11、h2，可选 aioquic | h11 或 httptools 处理 HTTP/1.1 |
| WebSocket | wsproto | 可选 websockets 或 wsproto 等实现 |
| 多进程 | 独立启动用 spawn，也可交给 Gunicorn | 自带进程管理器使用 spawn，也可搭配 uvicorn-worker |
| WSGI | 内置 `WSGIWrapper` | 内置 WSGI 接口已弃用，部署时可用外部适配器 |

具体选项可参考 [Uvicorn 的设置文档](https://www.uvicorn.org/settings/)。如果客户端到反向代理走 HTTP/2，代理到应用服务器走 HTTP/1.1，应用看到的 `scope["http_version"]` 仍然是 `"1.1"`。部署 gRPC 时要确认代理到后端这一段怎样转发 HTTP/2 帧和 trailers。

## 6. 从回归测试读源码

如果只打算跟一次调用栈，我建议先看 `tests/protocol/test_h2.py` 里的 `test_eager_trailers_only_keeps_upload_window_open`。它用 h2 客户端直接和服务端协议对象交换字节，在应用已经退出的情况下继续上传。整个过程不需要启动外部服务器。

其他几个容易看漏的时序，也可以从测试反查实现。

| 想观察的行为 | 仓库里的测试入口 |
|---|---|
| 前一个应用晚退出，后一个请求仍然正常 | `tests/protocol/test_h11.py` 的 `test_late_app_exit_does_not_close_next_request` |
| 零窗口与早到的请求体 | `tests/protocol/test_h2.py` 的 `test_zero_initial_window` |
| 一条流背压时，同连接 GET 仍能完成 | `tests/protocol/test_h2_backpressure.py` |
| WebSocket 先发 Close 回帧再发 GOAWAY | `tests/protocol/test_h2.py` 的 `test_shutdown_flushes_websocket_close_before_goaway` |
| SSE 或 WebSocket 写入阻塞时关停 | `tests/asyncio/test_run.py` 和 `tests/trio/test_tcp_server.py` |
| Gunicorn 参数映射和真实 worker 启动 | `tests/test_workers.py` 和 `tests/e2e/test_gunicorn.py` |

从源码仓库根目录可以先运行下面这组测试。环境里需要装好项目及相应的测试依赖。

```bash
python -m pytest -q tests/protocol/test_h2.py tests/protocol/test_h2_backpressure.py
```

遇到“响应已经返回，连接却还没结束”时，我通常会先看三个地方。应用有没有返回，`stream_buffers` 里还有没有待发数据，客户端有没有结束自己的发送方向。把这三个问题分开，就能判断接下来该查 ASGI 生命周期、发送窗口，还是接收端的流控记账。
