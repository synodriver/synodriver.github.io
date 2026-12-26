---
date: '2026-12-18T23:23:00+08:00'
draft: false
title: 'UZG-01 抢险记'
author: 'synodriver'
tags: ["zigbee2mqtt", "zigbee", "esp32", "iot", "运维"]
---

# UZG-01 抢险记

家里的 Zigbee 网关一直用得好好的，12 月 16 日凌晨突然开始掉线。打开群晖的 Container Manager，Zigbee2MQTT（下文简称 Z2M）翻来覆去地报同一个错。

```text
Error: Failed to connect to the adapter (Error: SRSP - SYS - ping after 6000ms)
```

奇怪的是，网关的网页能打开，网口是 100 Mbps，连 Zigbee 固件版本都写着 `20250321`。后来把 704 KiB 的 Flash 读出来一数，里面一共才 **8 个字节不等于 `0xFF`**。那网页上的版本号是哪来的？

---

## 壹·先找第一次掉线

ZigStar UZG-01（wghaos版） 里面有两颗芯片。ESP32 跑 XZG，负责网页、网络和串口转发。CC2652P7 跑 TI 的 Z-Stack 协调器固件，负责 Zigbee 网络。平时 Z2M 这样跟它通信。

```text
群晖 Docker 里的 Z2M ── TCP 6638 ──> ESP32 / XZG ── UART 115200 ──> CC2652P7
```

出问题时用的是 Zigbee2MQTT 2.14.1，zigbee-herdsman 10.9.2。先把容器退出的原因和应用日志分开看。

```bash
docker inspect -f 'status={{.State.Status}} oom={{.State.OOMKilled}} exit={{.State.ExitCode}} restarts={{.RestartCount}}' zigbee2mqtt
docker logs --since 12h zigbee2mqtt 2>&1 | grep -E 'Socket error|Adapter disconnected|Zigbee2MQTT started|SRSP|WATCHDOG|SIGTERM'
```

> 12 月 19 日补记：如果在群晖上连 `docker inspect` 都卡住了，先看[第七节的排查过程](#synology-dblog)。那次排查里，一条提前结束的日志查询很可能给几天后的掉线埋了个坑。

容器最后一次收到的是 `SIGTERM`，退出码 0，没有被 OOM 杀掉。日志里还能看到 Z2M 自带的 watchdog 等一会儿又拉起进程，难怪 Docker 统计的重启次数跟看到的启动日志对不上。

把时间往前翻，才发现最开始报的错跟最后一个不一样。下面是北京时间。

| 时间 | 发生了什么 |
| --- | --- |
| 01:37 至 05:43 | 7 次 `read ECONNRESET`，每次都重新读到了协调器版本，Z2M 启动成功 |
| 06:12:08 | TCP 连接再次被重置，2 秒后重新连上 |
| 06:12:53 | 启动 Zigbee 网络时等了 40 秒，报 `SRSP - APP_CNF - bdbStartCommissioning after 40000ms` |
| 06:14:12 起 | 连最简单的 `SYS - ping` 都超时，前后一共 17 次 |

对照 NanoMQ 的日志，前几次掉线时，XZG 自己的 MQTT 客户端也在前后几秒内重新上线。光看这些日志还分不清是网关重启了，还是网络出了问题。到了 06:12 以后，即便 TCP 已经连上，Zigbee 这一头也没能恢复。

我在六点半前后试过断电，还把 XZG 升到了 `20261115`，照样超时。翻时间线有个好处，至少知道这个故障在升级之前就出现了。

---

## 贰·网页上的版本号居然是缓存

打开 XZG 的 **Tools** 看网关自己的日志，这几行比 Z2M 的报错有用得多。

```text
[2876]  | [RCP] Chip: CC2652P7
[2887]  | [RCP] Flash size: 704 KB
[11129] | [RCP] FW: Unknown! Check serial speed!
```

两头配置都是 115200，Z2M 用的也是 `adapter: zstack`。再往下看，能看到 Z2M 连进来以后往串口发的数据。

```text
[130248] -> ef
[131251] -> fe 00 21 01 20
[137258] -> fe 00 21 01 20
[143264] -> fe 00 21 01 20
```

`fe 00 21 01 20` 是 TI ZNP 的 `SYS_PING` 请求。这里的 ping 要等 CC2652P7 上的程序回答。那一段日志有 11 条 `->`，一条 `<-` 都没有。

那为什么首页还有固件版本？翻了 [XZG 这个版本的 web.cpp](https://github.com/xyzroe/XZG/blob/20261115/src/web.cpp#L1924-L1934)，发现实时查询失败时，网页会回退到上次保存的 `systemCfg.zbFw`，同时设置 `zbFwSaved = true`。前端把这个版本号显示成了*斜体*。

还真有人在 [XZG #152](https://github.com/xyzroe/XZG/issues/152) 被这个斜体坑过。下次再碰到，先看启动日志里有没有真正读到 `[RCP] FW`。

---

## 叁·万一刷坏了，家里的设备怎么办

当时已经准备换协调器了。比买个新网关麻烦得多的是要把家里的设备挨个翻出来重新配对。先停掉 Z2M，找到容器里 `/app/data` 对应的宿主机目录。

```bash
docker stop zigbee2mqtt
docker inspect -f '{{range .Mounts}}{{println .Source "->" .Destination}}{{end}}' zigbee2mqtt
```

我这里是 `/volume1/docker/zigbee2mqtt/data`。刷机前建议把整个目录另存一份，尤其要检查这三个文件。

| 文件 | 我检查的内容 |
| --- | --- |
| `coordinator_backup.json` | 备份时间、协调器 IEEE 地址、网络参数和设备密钥 |
| `database.db` | 协调器和每个设备的 IEEE 地址能否跟备份逐一对上 |
| `configuration.yaml` | `network_key`、`pan_id`、`ext_pan_id`、`channel` 是否与备份一致 |

最近一次备份是 12 月 15 日 05:32。数据库里有 10 个路由设备、6 个终端设备，备份里的 16 个地址全部对得上，也都有链路密钥。原协调器的 IEEE 地址和芯片里读出来的一致。

这里有两种备份。Z2M 的网络备份能用来恢复配网信息，接下来做的 Flash Dump 则用来看芯片里到底还有什么。两者都可能包含密钥，别往公开仓库里传。

如果真要换硬件，优先选继续用 `zstack` 的协调器，按 [Z2M 的迁移说明](https://www.zigbee2mqtt.io/guide/faq/#how-do-i-migrate-from-one-adapter-to-another) 处理原协调器的 IEEE 地址。考虑到这次想再刷一下系统，死马当活马医，没改 IEEE，也用不着重新生成网络密钥。

---

## 肆·让 CC2652P7 进入 BSL

卖家建议用 ZigStar GW Multi Tool 重刷。我用的是 [XZG Multi-Tool](https://github.com/xyzroe/XZG-MT) 0.4.4，这里有两个容易走弯路的地方。

### 4.1 USB 插上了，COM 口选哪个

电脑上已经有好几个 COM 口，差点选了原来接着的 CH347。刚插进来的 CP2102 在设备管理器里报代码 28，连驱动都没装上。

又翻到 [工具作者给 UZG-01 用户的回复](https://github.com/xyzroe/XZG-MT/issues/96)。这块板的 USB 转串口没有把 DTR、RTS 接到 Zigbee 芯片的 BSL、RST 上，工具靠这两根线没法自动切换烧录模式。最后我接回网线，走 LAN。

### 4.2 TCP 能连，点 Dump flash 却只出来一个叉

Windows 上运行 [XZG-MT 网桥](https://github.com/xyzroe/XZG-MT/releases)，用浏览器打开它提供的 `http://localhost:8765/`。直接打开公网的 [mt.xyzroe.cc](https://mt.xyzroe.cc/) 会发现 TCP 模式不可用。

我第一次连上时读到了芯片型号，工具随后复位芯片，尝试查询应用固件。再点 `Dump flash`，日志就停在 `Starting flash dump...`。网关这边每次只看到一条 `-> 55 55`，没有同步应答。

**端口号 6638 右边有个链条图标，点开才看得到 Control strategy。** 我在这里把 `Pin` 切到 `Mode`。XZG 已经提供了进入 BSL 和复位的完整操作，调用对应接口就行。

| 选项 | 这台 UZG-01 的设置 |
| --- | --- |
| Family | TI CCXX52 |
| TCP | 网关的局域网 IP，端口 `6638` |
| Control strategy | Mode |
| BSL | XZG Firmware → BSL mode，`GET http://{HOST}/cmdZigBSL` |
| RST | XZG Firmware → RST make，`GET http://{HOST}/cmdZigRST` |
| Baud change | None |
| Already in BSL | 关闭，由工具控制进入 BSL |

重新连接，再点一次 `Dump flash`，这回总算开始读了。

```text
Entering BSL: conn=tcp strategy=mode implyGate=false findBaud=false
BSL OK. ChipId packet: 1202f000
Chip model: CC2652P7
Flash size: 720896 bytes (704 KB)
CC26xx: Flash starts at 0x0, block size: 252 bytes
Reading 720896 bytes in 2861 blocks...
```

---

## 伍·刚读了 37 KiB 又挂了

```text
Warning: Failed to read at 0x92ac: Error: CCTOOLS: timeout receiving packet
Warning: Failed to read at 0x93a8: Error: CCTOOLS: timeout waiting for ACK/NACK
Warning: Failed to read at 0x94a4: Error: CCTOOLS: timeout waiting for ACK/NACK
```

第一条在等数据包，后面连 ACK 都等不到了。回头看 XZG 串口收发记录，把相邻两次读取放在一起就很有意思。

| 起始地址 | 请求的数据长度 | XZG 记录到的返回字节数，含 ACK 和包头 |
| --- | --- | --- |
| `0x91B0` | 252 | 120 + 136 = 256 |
| `0x92AC` | 252 | 255 |
| `0x93A8` | 252 | 0 |

正常一轮是 2 字节 ACK、1 字节长度、1 字节校验和以及 252 字节数据。第一次超时恰好少了一个字节，至于丢在哪一环，单凭这份日志看不出来。

再翻 Multi-Tool 的 `flasher.js`，发现 0.4.4 里 CC26xx 的读取块大小写死成了 252。更要命的是，`dumpFlash()` 遇到读取异常会把失败的那一块填成 `0xFF`，然后接着读。**哪怕最后拿到了一个大小刚好 704 KiB 的文件，也不能靠文件大小判断有没有读全。**

这次单独做了个只读页面 `Dump64.html`，复用原来的网桥和 TI 读取逻辑。用之前先在原版页面点 `Disconnect`，网桥程序继续运行。每次读 64 字节，一共 11,264 块。读失败就停在原地址，重新连接并确认芯片身份后再续读。进度保存在内存里，刷新页面就没了。

下面摘出核心逻辑，`radio` 和 `crc32` 分别代表工具里的 TI 通信对象和本地 CRC32 函数。

```javascript
const data = new Uint8Array(720896)
let offset = 0

async function readFlash(radio, crc32) {
    while (offset < data.length) {
        const block = await radio.memReadBlock(offset, 64)
        if (block.length !== 64) throw new Error("数据块不完整")
        data.set(block, offset)
        offset += block.length
    }
    const deviceCRC = await radio.crc32Cc26xx(0, data.length)
    if (deviceCRC !== crc32(data)) throw new Error("整片 CRC32 不一致")
    return data
}
```

换成 64 字节以后读完了。芯片算出来的整片 CRC32 和本地文件一致，都是 `0x3932C6CB`。这次读取没有用 `FF` 填补失败的块。

用 Python 看看读到了什么。

```python
from pathlib import Path
from zlib import crc32

data = Path("dump.bin").read_bytes()  # 换成实际的 Dump 文件名
print(len(data), hex(crc32(data)))
print(data[:16].hex(" "))
print("非 FF 字节数", len(data) - data.count(b"\xff"))
```

```text
720896 0x3932c6cb
ff ff ff ff ff ff ff ff ff ff ff ff ff ff ff ff
非 FF 字节数 8
```

对照原版固件，开头 16 个字节应该是 `00 30 02 20 b9 54 02 00 b9 70 02 00 b9 70 02 00`。这份 Dump 连地址 0 开始的中断向量表都空了，剩下 8 个字节全是 `0xC5`，分布在末尾的芯片配置区。难怪应用程序不回话。BSL 在芯片的 ROM 里，所以这时候还能进烧录模式，能读型号，也能读 Flash。

---

## 陆·重刷协调器固件

这里又碰到一件容易让人犹豫的事。芯片丝印是 **CC2652P7**，下载的固件文件名开头却是 **CC1352P7**。

查了 [UZG-01 刷机手册](https://uzg.zig-star.com/flashing-and-updating/) 和 [XZG 的固件清单](https://github.com/xyzroe/XZG/blob/zb_fws/ti/manifest.json)，这台 P7 版网关对应的就是下面这个 Coordinator 镜像。早期 UZG-01 还有 CC2652P2 版本，选文件前先看 BSL 读到的型号。

| 项目 | 本次使用的文件 |
| --- | --- |
| 固件 | [CC1352P7_coordinator_20250321.bin](https://raw.githubusercontent.com/xyzroe/XZG/zb_fws/ti/coordinator/CC1352P7_coordinator_20250321.bin) |
| 串口波特率 | 115200 |
| 文件 CRC32 | `0xA39C59B7` |
| SHA256 | `ac396e5f554f059704cda3269f43b3da14ee0f63d72dcaece48126de28370694` |

**不要把刚才读出来的空白 Dump 当成固件刷回去。** 我这次确认应用区已空，Z2M 的备份也检查过了，才按下面的步骤重刷。擦除会清掉芯片上的网络数据，单凭一个 `SYS - ping` 超时就做这一步可不划算。

1. 保持 Z2M 停止，断开只读页面的连接，回到原版 Multi-Tool。沿用 TCP 和 `Mode`，再次确认型号、容量和 IEEE 地址。
2. 在 **Firmware → Local** 选择上面的 `coordinator` 文件，勾上 **Erase、Write、Verify** 再点 **Start**。保持供电、网线和浏览器页面稳定。
3. 等到 `Verify OK`，确认设备与本地的 CRC32 一致。只看到 `Write done` 还不算校验通过。若超时或校验失败，保留日志，先排查连接。
4. 复位协调器，断开 Multi-Tool，保留 Z2M 原来的整个数据目录，启动 `zigbee2mqtt` 容器。

```bash
docker start zigbee2mqtt
docker logs --tail 100 zigbee2mqtt
```

最后看两件事，Z2M 能不能重新读到协调器固件版本，原来配对的设备有没有新的数据上报。以前保存在 `state.json` 里的旧数值也能显示在前端，所以我更关心后者。最简单的办法是触发一次门磁，或者打开再关掉一盏灯，盯着 MQTT 里对应设备的消息看状态有没有跟着变。

12 月 18 日，重刷之后 Z2M 已经能重新收到设备数据了。至于 16 日凌晨为什么反复掉线，又是什么时候、什么原因把 Flash 擦空的，现有日志还没法还原。能确定的是，**读到芯片型号、读到正在运行的固件版本、收到设备新上报的数据，分别验证了三件事**。下次再看到那个斜体版本号，知道该先去翻哪份日志了。

---

## 柒·第二天又掉线了，这次查到了群晖的 db 日志驱动 {#synology-dblog}

12 月 19 日，Home Assistant 里的 Zigbee 设备又集体离线了。这回 XZG 实时读到了 `20250321`，网关自己的 MQTT 连接也还在。去群晖重启 Z2M，`restart` 卡住，`stop` 也卡住。最奇怪的是，`docker ps` 秒回，显示 `Up 17 hours`，单独查这个容器的 `docker inspect` 却一直不返回。

### 7.1 容器显示 Up，进程还在吗

下面的命令在群晖上用 root 执行。我这台的 Container Manager 版本是 `24.0.2-1707`，其他版本的 socket 和日志路径可能不同。先给查询加个超时，免得终端也跟着挂在那里。

```bash
name=zigbee2mqtt
docker ps -a --filter "name=^/${name}$" --format '{{.Names}} {{.Status}}'
timeout 3 docker inspect -f '{{.State.Status}} {{.State.Pid}}' "$name"
echo $?  # 我这里是 124，查询超时

cid=$(docker ps -aq --no-trunc --filter "name=^/${name}$")
sock=/var/run/docker/containerd/containerd.sock
timeout 4 ctr -a "$sock" -n moby tasks ls | awk -v id="$cid" 'NR == 1 || $1 == id'
```

同一台 NAS 上，`inspect` 其他容器能正常返回。再看 Docker 底下实际管理进程的 containerd，结果就对不上了。

```text
zigbee2mqtt Up 17 hours
TASK              PID      STATUS
8d746ffed92c…     15257    STOPPED
```

拿上面查到的 PID 跑 `ps -p 15257 -o pid,ppid,stat,comm`，只剩表头。**进程已经退出，Docker 还卡在清理这一步。** 但这只能解释下午为什么停不掉容器。早上设备为什么就离线了？

### 7.2 两份日志，最后一条差了三天

Z2M 自己往 `/app/data/log` 写一份文件，容器的标准输出还会交给 Docker 记一份。平时两边内容差不多，这回绕开 `docker logs`，直接比较文件时间，发现了第一条线索。

```bash
data=/volume1/docker/zigbee2mqtt/data
dir=/volume1/@docker/containers/${cid:?先确认查到了完整的容器 ID}
docker info --format '{{.LoggingDriver}}'
python3 -c 'import json,sys; print(json.load(open(sys.argv[1]))["LogConfig"]["Type"])' "$dir/hostconfig.json"
ls -lt "$data"/log/*/log.log | head -3
stat -c '%y %n' "$dir/log.db"
# 下面两条适用于这版群晖的 db 驱动。最后一条记录的时间是 UTC。
sqlite3 -readonly "$dir/log.db" 'PRAGMA quick_check;'
sqlite3 -readonly "$dir/log.db" 'SELECT c2created FROM log_content ORDER BY docid DESC LIMIT 1;'
```

`docker info` 给的是默认驱动，容器可以单独指定，所以又只读查了这个容器的 `hostconfig.json`。两处都是 `db`。这里的 **`log.db` 是群晖用来存容器日志的 SQLite 文件**，跟前面存 Zigbee 设备的 `database.db` 是两回事。把 NanoMQ 的时间也换成北京时间，按顺序排一下。

| 时间 | 看到的记录 |
| --- | --- |
| 12 月 16 日 06:39:12 | Docker 的 `log.db` 最后一条还是上次停机的日志 |
| 12 月 18 日 23:19:05 | Z2M 文件日志出现 `zigbee-herdsman started (restored)`，NanoMQ 记录客户端上线 |
| 12 月 19 日 09:24:40 | Z2M 文件日志停在一条普通的 `MQTT publish`，没看到退出或协调器断开的报错 |
| 09:26:07 | NanoMQ 记录同一个客户端离线 |
| 16:19:11 | Docker 等了 10 秒还没停下来，开始强制终止容器 |

也就是说，昨晚重刷成功后，Z2M 明明跑了十个小时，Docker 这边却连一条启动日志都没写进去。`quick_check` 返回 `ok`，只能说明没查出 SQLite 文件结构损坏。要知道写日志的代码卡在哪儿，还得看 `dockerd` 自己。

### 7.3 给 dockerd 拍一张堆栈快照

Docker 支持用 [SIGUSR1 导出守护进程的调用栈](https://docs.docker.com/engine/daemon/logs/#force-a-stack-trace-to-be-logged)。这一步要在重启套件**之前**做，重启后就看不到当时谁在等谁了。

```bash
dp=$(cat /var/run/docker.pid)
ps -p "$dp" -o pid,comm
journalctl --no-pager "_PID=$dp" --since '1 hour ago' | grep -F "$cid"

# 确认目标是 dockerd。这个信号让它输出堆栈，服务继续运行。
if [ "$(cat "/proc/$dp/comm")" = dockerd ]; then
    kill -USR1 "$dp"
    sleep 1
fi
ls -lt /var/run/docker/goroutine-stacks-*.log | head -3
```

确认生成了新文件，再按空行分隔，保留每个 goroutine 的完整调用栈。只 grep 一个 `Mutex.Lock` 会看到一大堆等待，正常运行时也有，光数个数没什么用。

```bash
stack=$(ls -t /var/run/docker/goroutine-stacks-*.log | head -1)
awk 'BEGIN { RS=""; ORS="\n\n" }
     /DBLogger|logdb_impl.*tail|Unbuffered.*Write|handleContainerExit/ { print }' "$stack"
```

`journalctl` 里先后出现了 `Container failed to exit within 10s of signal 15` 和 `Container failed to exit within 10s of kill`。既然底层进程已经退出，我就从处理退出事件的 `handleContainerExit` 倒着找。下面把同一份快照里几段栈的函数名和等待时间摘出来，省略了中间调用。

```text
[sync.Mutex.Lock, 12 minutes]    handleContainerExit → CloseStreams → Unbuffered.Clean
[sync.Cond.Wait, 441 minutes]    CopyToPipe → Unbuffered.Write
[sync.Mutex.Lock, 1033 minutes]  Copier.copySrc → DBLogger.Log → logdb_impl.write
[chan send, 4878 minutes]        DBLogger.readLogs
[chan send, 4878 minutes]        logdb_impl.tail.func1
```

真正把这几段串起来的是**同一份快照里的对象地址**。可以拿自己栈里的地址再搜一遍，每次运行的值都可能不同。

```bash
awk 'BEGIN { RS=""; ORS="\n\n" } /0xc0009c8880|0xc00318a120/ { print }' "$stack"
```

- `Unbuffered.Clean` 等的锁和 `Unbuffered.Write` 对上了，地址是 `0xc0009c8880`。容器退出要关输出流，之前那次写入却还堵着。处理退出事件的任务没走完，连查状态的 `ContainerInspectCurrent` 也排队等锁，抓栈时已经积了 16 个请求。
- `logdb_impl.write` 等的锁是 `0xc00318a120`，好几个读日志的 `tail` 和负责刷盘的 `flusher` 也在等它。往前翻 12 月 17 日留下的旧快照，那两个卡在 `chan send` 的读日志任务连 goroutine 编号都没变。

16:31 抓栈时，日志写入已经等了 1033 分钟，倒推回去恰好是昨晚启动 Z2M 的时候。**日志驱动早就写不进去了，应用却过了好几个小时才掉线。** 我的推测是中间的缓冲区还能接一阵子数据，等到标准输出也写不动，Z2M 才跟着卡住。现场没有抓到当时 Node.js 的调用栈，这一步只能靠时间线推断。

### 7.4 查日志的人也踩了坑

最早那条卡住的 `readLogs`，从栈里的 `Since` 参数换算出来，查询起点是 12 月 9 日 07:13:13。往后加七天，正好对上 16 日早上排查协调器时跑过的一条命令，`docker logs --since 168h zigbee2mqtt 2>&1 | head -c 38`。当时只想知道日志最早保留到了哪天，`head` 拿到 38 个字节就退出了。

终端早就回到了提示符，守护进程里负责往外发日志的任务却一直没退。**提前截断输出很可能触发了这版群晖日志驱动的阻塞**，我没有在生产机上再跑一遍来复现。前面用 `ls | head` 截的是文件列表，不会去读 Docker 的日志流。

最后重启群晖的 Container Manager 服务，Z2M 恢复了。重启套件会影响同一台 NAS 上的其他容器，先留好堆栈，再挑时间操作。恢复后再看 `docker inspect` 能不能正常返回、两份日志有没有新记录，最后触发一个传感器，确认 Home Assistant 收到了新的状态。

现在只想看最近 100 行，直接用 `docker logs --tail 100 zigbee2mqtt`，让 Docker 自己限制返回量。遇到 `docker logs` 或 `inspect` 已经卡住的情况，就直接看挂载目录里的 `log.log`。如果同样的问题反复出现，还可以在重建容器时单独给 Z2M 换成带轮转的 `json-file` 驱动。
