---
date: '2026-12-26T00:00:00+08:00'
draft: false
title: 'Zigbee 协议详解：从 802.15.4、ZCL 到 ESPHome 的官方实现'
author: 'synodriver'
tags: ["zigbee", "zcl", "esphome", "esp-idf", "esp32", "home-assistant", "iot", "embedded"]
---

# Zigbee 协议详解：从 802.15.4、ZCL 到 ESPHome 的官方实现

ESPHome 里的一个温度传感器调用 `publish_state(23.45f)`，ZHA 或 Zigbee2MQTT 里的温度就变成了 `23.45 °C`。如果把这段通信拆开看，会碰到一串数字：`0x0104`、`0x0402`、`0x0000`、`0x29`。它们分别代表 Profile、Cluster、Attribute 和数据类型。同一个 `0x0000` 放到别的位置，还可能是协调器的网络地址。

这篇文章就沿着这次温度上报往下走。先看 Zigbee 怎么入网、寻址和描述设备，再把一条 ZCL 报文拆到字节。最后回到 ESPHome，看 YAML 怎么变成 endpoint 和 attribute，以及网关发来的开关命令怎么一路走回 ESPHome 的实体。

> 源码版本选用本地 ESPHome `origin/dev` 的 `70d7e164`，其 Zigbee 目录与本地工作区一致。该组件声明依赖 `espressif/esp-zigbee-lib` 2.1.1，对应本地 ESP Zigbee SDK `9787e9b` 的组件版本。驱动部分参考 ESP-IDF `v6.1.1`（`051e4c4`）。下文以 ESP32-C6 的原生 802.15.4 路径为例。ESPHome 也有 Zephyr 后端，对应 `zigbee_zephyr.py` 和 `zigbee_zephyr.cpp`。[ESPHome 源码](https://github.com/esphome/esphome/tree/70d7e164ef724ebf64977ab12ce224071f441c6b/esphome/components/zigbee) · [SDK 组件清单](https://github.com/espressif/esp-zigbee-sdk/blob/9787e9b2727afbc67923f6f55d407a441cc45e29/components/esp-zigbee-lib/idf_component.yml)

## 一、Zigbee 的一帧到底分几层

### 1.1 从无线电到温度值

以一条普通、未分片的 Zigbee 应用数据帧为例，去掉可选字段后，可以按下面的顺序理解。实际空口帧还会随寻址方式、安全设置和路由方式增加字段。

```text
IEEE 802.15.4 PHY    同步前导码 / SFD / 长度
└─ IEEE 802.15.4 MAC MAC 头 / Zigbee NWK 帧 / FCS
   └─ Zigbee NWK     NWK 头 / APS 帧（可受 NWK 安全保护）
      └─ Zigbee APS  APS 头 / 应用负载（可额外使用 APS 安全）
         └─ ZCL    帧控制 / 事务序号 / 命令 ID / 命令负载
```

| 层 | 负责什么 | 放到温度上报里看 |
| --- | --- | --- |
| IEEE 802.15.4 PHY / MAC | 收发、信道、信道侦听、相邻节点间的帧确认 | 温度节点如何把这一跳的帧发给父节点 |
| Zigbee NWK | 组网、网络短地址、多跳路由 | 帧的最终目的地是协调器，中途可以经过路由器 |
| Zigbee APS | 应用寻址、Profile 和 Cluster 分发、绑定、组投递、可选确认 | 把数据交给目标 endpoint 上的温度 cluster |
| Zigbee ZDO / ZDP | 设备发现、描述符、绑定及网络管理 | 网关如何得知这个设备有 endpoint 1、支持温度测量 |
| Zigbee ZCL | 属性、命令、数据类型和上报约定 | `INT16` 的 `2345` 表示 `23.45 °C` |

ZDO（Zigbee Device Object）占用 endpoint `0`。ZDP（Zigbee Device Profile）定义它用来交换的管理消息，通常以 Profile ID `0x0000` 通过 APS 传输。应用 endpoint 上的 ZCL 与 endpoint `0` 上的 ZDP 是两条不同的应用路径。抓包时看到 `Simple_Desc_req`，应该按 ZDP 解析。看到温度属性上报，才按 ZCL 解析。[CSA Zigbee](https://csa-iot.org/all-solutions/zigbee/) · [Espressif APS 指南](https://github.com/espressif/esp-zigbee-sdk/blob/9787e9b2727afbc67923f6f55d407a441cc45e29/docs/en/user-guide/aps.rst)

### 1.2 信道、帧大小和三种确认

ESP32-C6 这里走 2.4 GHz IEEE 802.15.4，信道编号 `11–26`，中心频率从 `2405 MHz` 到 `2480 MHz`，间隔 `5 MHz`，物理层速率 `250 kbit/s`。PHY 的 PSDU 上限是 `127` 字节，MAC 头、FCS、NWK 和 APS 头、安全开销都要从中扣掉。应用实际能放多少字节，要看这一帧用了哪些字段。ZCL 里几个字节就能上报一次温度，这在低速、共享信道上很实用。

调试时常见三种看起来都像“收到了”的信号。

| 确认 | 谁给谁 | 能说明什么 |
| --- | --- | --- |
| MAC ACK | 这一跳的接收方给上一跳的发送方 | 相邻收发方之间完成了这次链路层确认。多跳时中继也会回自己的 ACK |
| APS ACK | 请求 APS 确认的单播，由目标设备在 APS 层返回 | 目标 APS 层收到了帧。应用命令的执行结果还要看上层 |
| ZCL 响应 | 应用层向发起方返回 | 读属性响应会带数据或状态，Default Response 会带原命令 ID 和状态码 |

例如开关命令已经收到 MAC ACK，继电器仍可能没有动作。帧还要走到目标 endpoint，协议栈还得找到相应的 On/Off server，并把状态更新交到应用。

## 二、谁组网，谁路由，谁能睡觉

| 网络角色 | 做什么 | 常见设备 |
| --- | --- | --- |
| Coordinator（协调器） | 建立网络，使用网络短地址 `0x0000`。在家用集中式网络里通常也承担 Trust Center | ZHA 或 Zigbee2MQTT 所连接的协调器固件 |
| Router（路由器） | 除了提供自己的应用功能，也参与路由转发，可以接纳子设备 | 常供电插座、部分灯具、中继器 |
| End Device（终端设备） | 经父节点收发，自己不转发其他设备的包。可以常开接收，也可以设置为 sleepy | 温湿度计、门磁、无线按钮 |

一条多跳单播里，**MAC 目的地址指向下一跳，NWK 目的地址指向最终节点**。也就是说，路由器转发时会换掉这一跳的 MAC 寻址信息，应用仍在给同一个目标 endpoint 发送。路由发现可通过 Route Request / Route Reply 建立路径。集中收集数据的网络也可能用 many-to-one 路由和源路由维护到各设备的路径。

Sleepy End Device 平时关闭接收机。父节点可以为它暂存待下发的数据，子设备醒来后用 MAC Data Request 轮询。`polling_interval` 控制的是轮询时机，父节点允许子设备多久不出现属于另一项超时机制。传感器采样周期和 ZCL 上报间隔又是两件事。比如温度每 5 秒采样一次，上报仍可以设置为变化了 `0.50 °C` 或到 `300` 秒才发。

### 2.1 IEEE 地址、网络短地址和 PAN ID

| 字段 | 宽度 | 用途 |
| --- | --- | --- |
| IEEE 地址 / Extended Address | 64 bit | 设备身份。网关通常用它关联设备记录，单播绑定表也用它标识目标设备 |
| NWK 短地址 | 16 bit | 设备在当前网络上的路由地址。重新加入后有可能改变 |
| PAN ID | 16 bit | MAC 侧的短网络标识，相邻网络可能碰到相同值 |
| Extended PAN ID | 64 bit | Zigbee 网络标识，用于识别要加入或恢复的网络 |
| Endpoint | 8 bit | 某个节点上的应用入口，例如 `1` 是温度，`2` 是开关 |

所以网关看到同一个 IEEE 地址换了短地址，应该更新路由寻址所用的信息。此前配过的设备仍可以是同一个设备。协调器的 `0x0000` 是 NWK 地址，包里的 `dst_ep = 0` 则会把应用负载交给 ZDO。

### 2.2 第一次入网和以后重启

BDB（Base Device Behavior）规定了初始化、组网、Network Steering 等 commissioning 行为。在常见的集中式家用网络里，协调器已经建网，用户在网关打开 permit join，待入网设备扫描信道并找到允许加入的父节点。在初始关联流程中，设备取得网络地址，Trust Center 根据网络策略完成授权与网络密钥分发。随后设备可发出 `Device_annce`，网关再发 `Active_EP_req`、`Simple_Desc_req`，按需读 Basic cluster 的型号、厂商并配置绑定与上报。不同设备和网关的实际交换顺序会有所差异。

Zigbee 的常见网络安全配置使用 AES-128 CCM* 和帧计数器来保护帧并拒绝重放。**Network Key** 由网络内设备共享，用于 NWK 层保护。**Link Key** 用于 APS 层的设备间保护，Trust Center 链路密钥也用于入网等管理过程。安装码属于生成初始链路密钥的一种途径。首次加入和重启恢复依赖的状态因此不同。正常重启时协议栈可以从非易失存储恢复已有网络状态，掉线后的 rejoin 则尝试重新建立网络连接和父子关系。[Espressif BDB 接口](https://github.com/espressif/esp-zigbee-sdk/blob/9787e9b2727afbc67923f6f55d407a441cc45e29/components/esp-zigbee-lib/include/ezbee/bdb.h) · [Espressif 安全接口](https://github.com/espressif/esp-zigbee-sdk/blob/9787e9b2727afbc67923f6f55d407a441cc45e29/components/esp-zigbee-lib/include/ezbee/secur.h)

## 三、ZCL 怎样描述一个设备

### 3.1 Endpoint → Cluster → Attribute

假设一个 ESP32-C6 同时提供温度和开关。网关 interview 期间从 `Simple Descriptor` 能看到每个 endpoint 的 Profile ID、Device ID、设备版本以及 input / output cluster 列表。下面只列出主要 cluster，实际设备类型模板可能还会添加其他 cluster。

```text
ESP32-C6（同一个 IEEE 地址）
├─ Endpoint 0   ZDO
├─ Endpoint 1   Profile 0x0104，Temperature Sensor
│  ├─ Basic                   0x0000  Server
│  ├─ Identify                0x0003  Server
│  └─ Temperature Measurement 0x0402  Server
│     └─ MeasuredValue        0x0000  INT16，单位 0.01 °C
└─ Endpoint 2   Profile 0x0104，On/Off 应用设备
   ├─ Basic                   0x0000  Server
   ├─ Identify                0x0003  Server
   └─ On/Off                  0x0006  Server
      └─ OnOff                0x0000  BOOL
```

`0x0104` 是 Home Automation Profile ID，Device ID 则描述 endpoint 采用的设备类型。ZCL cluster 定义一组相关的属性和操作，Device ID 和 cluster ID 各有自己的编号空间。上面两个 endpoint 都有属性 `0x0000`，温度值和开关状态的含义由各自的 cluster 决定。对同一个 endpoint 和 cluster，还要区分本地是 server 还是 client。厂商扩展也可能引入 manufacturer code 作为区分条件。

通常 server 持有状态并实现 cluster 的服务，client 发起操作或消费结果。Simple Descriptor 的 input cluster 列表对应 server，output 列表对应 client。这里的 input / output 描述角色，server 照样能主动发数据。温度报告就是 **server → client**。同样，协调器也可以作为 On/Off client 去控制路由节点或终端设备上的 On/Off server。这里的 client / server 和网络角色是两套概念。[Espressif AF 接口](https://github.com/espressif/esp-zigbee-sdk/blob/9787e9b2727afbc67923f6f55d407a441cc45e29/components/esp-zigbee-lib/include/ezbee/af.h)

### 3.2 ZCL 帧头和两类命令

```text
Frame Control（1 B）
[Manufacturer Code（2 B，小端，仅厂商特定位为 1 时出现）]
Transaction Sequence Number（1 B）
Command ID（1 B）
Payload（由命令定义）
```

| Frame Control 位 | 含义 |
| --- | --- |
| bit 0–1 | Frame Type，`00` 为全局命令，`01` 为 cluster-specific 命令 |
| bit 2 | Manufacturer Specific，置位时帧头带厂商代码 |
| bit 3 | Direction，`0` 是 client → server，`1` 是 server → client |
| bit 4 | Disable Default Response，控制该帧是否请求通用的默认响应。专用响应由相应命令规则定义 |
| bit 5–7 | 保留 |

全局命令共用读写、发现、上报等机制，例如 `Read Attributes`（`0x00`）、`Write Attributes`（`0x02`）、`Configure Reporting`（`0x06`）、`Report Attributes`（`0x0A`）、`Default Response`（`0x0B`）。Cluster-specific 命令在各个 cluster 里定义，例如 On/Off 的 `Off`（`0x00`）、`On`（`0x01`）、`Toggle`（`0x02`）。因此只看最后的 Command ID，连 `0x00` 是读属性还是关开关都分不出来。[Espressif ZCL 公共定义](https://github.com/espressif/esp-zigbee-sdk/blob/9787e9b2727afbc67923f6f55d407a441cc45e29/components/esp-zigbee-lib/include/ezbee/zcl/zcl_common.h)

TSN（Transaction Sequence Number）用于把 ZCL 请求和响应关联起来。它和 MAC 序号、APS counter、用于安全保护的 frame counter 各有用途。抓同一条读属性请求和响应时，拿 ZCL 的 TSN 匹配最直接。

### 3.3 把 `23.45 °C` 拆成 8 个字节

下面是手工构造的 ZCL 负载。外层 APS 已经给出了 Profile `0x0104`、Cluster `0x0402` 和源 endpoint `1`。这些字段放在 APS 头，因此从 ZCL 的第一个字节开始看，会直接看到 Frame Control。

```text
18 5A 0A  00 00 29 29 09
│  │  │   └───┘ │  └───┘
│  │  │  Attr ID│  Value = 0x0929 = 2345
│  │  │         └─ Type = 0x29 (INT16)
│  │  └─ Report Attributes
│  └─ Transaction Sequence Number
└─ Global / Server → Client / Disable Default Response
```

`00 00` 是 `MeasuredValue`，紧接着第一个 `29` 表示 `INT16`，后面的 `29 09` 才是数值，以小端存放。`2345 × 0.01 = 23.45 °C`。同样，`F3 FD` 作为 `INT16` 解出来是 `-525`，即 `-5.25 °C`。温度的无效值 `0x8000` 在报文里是 `00 80`，解析时要先处理这个特殊值，再换算单位。

读属性走另一条命令。下面请求和响应的 TSN 都是 `0x2A`。读响应里的属性 ID 后面多一个 status 字节，成功记录才接上数据类型和值。主动报告的记录没有这个 status 字节。

```text
00 2A 00  00 00                 Read Attributes
18 2A 01  00 00 00 29 29 09     Read Attributes Response（成功）
```

还有一些字段看起来像普通数值，单位却藏在 cluster 的定义里。相对湿度 `0x0405` 的 `MeasuredValue` 是 `UINT16`，每单位 `0.01 %RH`。Power Configuration `0x0001` 的 `BatteryPercentageRemaining`（`0x0021`）每单位 `0.5%`，所以 `200` 表示满电。ZCL 短字符串在字符前用一个字节存长度，例如 `04 64 65 6D 6F` 表示 `demo`。这一点在后面 Basic cluster 的 C++ 实现里也能看到。[Espressif 温度属性定义](https://github.com/espressif/esp-zigbee-sdk/blob/9787e9b2727afbc67923f6f55d407a441cc45e29/components/esp-zigbee-lib/include/ezbee/zcl/cluster/temperature_measurement_desc.h)

### 3.4 Configure Reporting、绑定和组地址

定时或按变化上报通常要做两件事。**Configure Reporting** 告诉属性的持有者何时上报，**APS binding** 告诉它默认往哪儿发。网关可以经 ZDO 发 `Bind_req`，在源设备上建立一条 `源 IEEE 地址 + 源 endpoint + cluster → 目标` 的绑定。目标可以是 `IEEE 地址 + endpoint`，也可以是组地址。直接指定单播目标的应用命令也能发包，SDK 不必先从绑定表找目的地。

下面给温度属性设置一个常见的上报条件。`min`、`max` 的单位是秒，`change` 的单位跟随属性的原始类型。

```text
00 29 06  00 00 00 29 05 00 2C 01 32 00
└──────┘  │  └───┘ │  └───┘ └───┘ └───┘
 ZCL 头   │ Attr ID│  min=5 max=300 change=50
          │        └─ INT16
          └─ Reporting Direction 0（配置属性持有者发送）
```

两个数字很好记。`5` 秒限制报告频率，温度相对于上一次报告变化到 `0.50 °C` 时可触发变化上报。`300` 秒是正常配置下没有足够变化时的上报间隔上限。这里的 **Reporting Direction** 是记录里的字段，和 ZCL 帧头里的 **Direction** 各自独立。模拟量记录带 `reportable change`，布尔这类离散量按变化处理，发送方向的记录里省略变化阈值。常见的特殊配置还有 `max = 0xFFFF`（停止报告）和 `max = 0`、`min != 0xFFFF`（关闭周期报告，保留变化触发）。[Espressif ZCL 上报指南](https://github.com/espressif/esp-zigbee-sdk/blob/9787e9b2727afbc67923f6f55d407a441cc45e29/docs/en/user-guide/zcl_general_report.rst)

组投递可以用同一个 `On` 命令控制多盏灯。各目标 endpoint 先加入一个组，发送方随后可以直接使用该组地址，或通过指向该组的绑定发送。组成员资格和发送方绑定表分别存放，收到组命令的设备根据本地成员表把消息交给相应 endpoint。这也解释了为什么“能单独开灯”与“能响应组命令”要分别确认。[Espressif Groups 指南](https://github.com/espressif/esp-zigbee-sdk/blob/9787e9b2727afbc67923f6f55d407a441cc45e29/docs/en/user-guide/zcl_groups.rst)

## 四、ESPHome 怎样把实体变成 Zigbee 设备

### 4.1 先看一份 YAML

这份例子在 endpoint `1` 放一个固定返回 `23.45 °C` 的模板传感器，在 endpoint `2` 放一个没有实体继电器的模板开关。开关的 `optimistic: true` 让它接到控制后直接发布新状态。把模板传感器换成真实的温度采集组件，Zigbee 侧的映射原理相同。[ESPHome Zigbee 组件文档](https://esphome.io/components/zigbee/)

```yaml
esphome:
  name: zigbee-zcl-demo

esp32:
  board: esp32-c6-devkitc-1
  framework:
    type: esp-idf

logger:

zigbee:
  model: zigbee-zcl-demo
  manufacturer: esphome
  router: false
  on_start:
    then:
      - logger.log: Zigbee stack started
  on_join:
    then:
      - logger.log: Zigbee joined

sensor:
  - platform: template
    name: Temperature
    device_class: temperature
    unit_of_measurement: "°C"
    accuracy_decimals: 2
    lambda: return 23.45f;
    update_interval: 5s
    endpoint: 1
    use_device_type: true
    cluster: device_class
    report: default

switch:
  - platform: template
    name: DemoOutlet
    optimistic: true
    device_class: outlet
    endpoint: 2
    use_device_type: true
    cluster: on_off
```

按照本版本的映射，endpoint `1` 声明 `TEMPERATURE_SENSOR`（Device ID `0x0302`），endpoint `2` 声明 `MAINS_POWER_OUTLET`（`0x0009`）。如果去掉 `device_class: outlet`，这里的 on/off 模板候选类型是 `ON_OFF_OUTPUT`（`0x0002`）。这三个 ID 都属于 endpoint 的设备类型。两个 endpoint 仍共用同一个网络节点的 IEEE 地址和短地址。网关最终创建什么实体，还取决于它怎样识别这些描述符、cluster 和属性。[ESPHome endpoint 映射](https://github.com/esphome/esphome/blob/70d7e164ef724ebf64977ab12ce224071f441c6b/esphome/components/zigbee/zigbee_ep_esp32.py) · [Espressif HA Device ID](https://github.com/espressif/esp-zigbee-sdk/blob/9787e9b2727afbc67923f6f55d407a441cc45e29/components/esp-zigbee-lib/include/ezbee/zha.h)

### 4.2 Python 先收集端点，再生成 C++

添加 `zigbee:` 后，`__init__.py` 的 schema 会检查平台和角色组合。ESP32 后端在这一版允许 C5、C6、H2、H21、H4、S31。`router` 默认 `false`，`router: true` 与 `sleepy: true` 互斥，`polling_interval` 也只允许用于终端。实体入口按需调用 `validate_sensor()`、`validate_switch()` 等函数，`internal: true` 的实体会被跳过。ESP32 实体的 `cluster`、`endpoint`、`use_device_type` 和 `report` 各自控制一部分映射。[组件入口](https://github.com/esphome/esphome/blob/70d7e164ef724ebf64977ab12ce224071f441c6b/esphome/components/zigbee/__init__.py) · [实体 schema](https://github.com/esphome/esphome/blob/70d7e164ef724ebf64977ab12ce224071f441c6b/esphome/core/entity_helpers.py)

温度例子走 `validate_sensor_esp32()`。`cluster: device_class` 让它从 `SENSOR_EP_CONFIGS` 取温度模板，检查单位是不是 `°C`，并得到 `TEMPERATURE_MEASUREMENT / SERVER / 0x0000 / INT16 / SCALE=100`。`setup_attributes()` 给需要连接到实体的属性声明代码生成 ID，后面用这个 ID 找到对应的 C++ 对象。通用传感器走 Analog Input（`0x000C`）的 `PresentValue`。门磁一类二值传感器可以走 Binary Input（`0x000F`），支持的 occupancy 类还可以映射到 Occupancy Sensing（`0x0406`）。如果开关保留 `cluster: generic`，它走 Binary Output（`0x0010`），应用语义跟这里演示的 On/Off 命令不同。[ESP32 实体映射和代码生成](https://github.com/esphome/esphome/blob/70d7e164ef724ebf64977ab12ce224071f441c6b/esphome/components/zigbee/zigbee_esp32.py)

`add_ep()` 把实体声明写入 `CORE.data`。手动填了 `endpoint` 的先按编号归并，同一 endpoint 内重复的 `(cluster ID, role)` 通常会报冲突。电池电压和电量属于同一个 Power Configuration cluster，组件允许合并其中不同的属性。没有显式编号的实体会在 `final_validate_esp32()` 调用 `create_ep()` 时，按 cluster 和设备类型规则尝试合并，再分配空闲编号。`use_device_type: true` 让实体为该 endpoint 主张自己的 Device ID，`false` 则放弃这个候选。有了这套规则，一个 endpoint 可以同时提供温度和湿度。两个温度实体各自都需要一个 `0x0402` server 时，通常需要分到不同 endpoint。没有实体时也会填一个占位 endpoint，Router 用 Range Extender 设备类型。[endpoint 合并与编号](https://github.com/esphome/esphome/blob/70d7e164ef724ebf64977ab12ce224071f441c6b/esphome/components/zigbee/zigbee_ep_esp32.py)

最终的代码生成大致是下面这条链。模板实体仍由 ESPHome 照常创建，Zigbee 属性对象通过回调挂在实体上。

```text
YAML 实体 → validate_*_esp32() → CORE.data 中的 endpoint 草稿
        → final_validate_esp32() / create_ep() → 分配编号、合并 cluster
        → esp32_to_code() → create_default_cluster() / add_cluster()
        → attributes_to_code() → 静态属性或 ZigbeeAttribute 对象
        → setup_sensor() / setup_switch() → add_component() → connect<T>()
```

### 4.3 C++ 建数据模型，SDK 注册描述符

`ZigbeeComponent` 持有 `ezb_af_device_desc_t`。`create_default_cluster()` 先让 `esphome_zb_zha_default_ep_desc_create()` 按设备类型创建 endpoint 描述符。匹配到 SDK 设备模板时，例如 Temperature Sensor，会调用 `ezb_zha_create_temperature_sensor()`。其他类型可以走通用 `ezb_af_create_endpoint_desc()`，再按生成的配置加 cluster。每个 endpoint 都会补上或更新 Basic server，并确保有 Identify server。Basic 里的厂商、型号、日期、版本等字符串由 `get_zcl_string()` 转成有长度前缀的格式。[描述符辅助函数](https://github.com/esphome/esphome/blob/70d7e164ef724ebf64977ab12ce224071f441c6b/esphome/components/zigbee/zigbee_helpers_esp32.c)

属性注册也会复用模板里已有的定义。`esphome_zb_cluster_add_or_update_attr()` 先看属性描述符是否存在，存在就更新初始值，有显式 access 标志时再更新权限。需要新增时，可以交给 SDK 的标准 cluster 添加函数，也可以按显式类型和权限添加。代码生成阶段还按实际用到的类型定义 `USE_ZB_DEVICE_*` 和 `USE_ZB_CLUSTER_*`，用条件编译缩小辅助函数的覆盖范围。等数据模型建好，`register_device()` 调 `ezb_af_device_desc_register()`，之后网关就可以通过 ZDO 读到对应的描述符。[C++ 组件入口](https://github.com/esphome/esphome/blob/70d7e164ef724ebf64977ab12ce224071f441c6b/esphome/components/zigbee/zigbee_esp32.cpp)

普通属性只需注册初值。需要与实体交换数据的属性还会记录到 `attributes_`，查找键是 `(endpoint ID, cluster ID, role, attribute ID)`。第三节特地把同一个 `0x0000` 放到两个 endpoint，在源码里就靠这组字段把它们区分开。

## 五、ESP Zigbee SDK 从哪里接手

### 5.1 ESPHome、SDK 和 ESP-IDF 的分工

```text
ESPHome   zigbee_esp32.py / zigbee_esp32.cpp / 属性适配类
          YAML 校验、实体映射、启动和入网策略、任务间事件转交
                     │ esp_zigbee_* / ezb_*
ESP SDK   esp_zigbee.h + include/ezbee/ + 目标芯片的静态库
          平台集成、NWK、APS、BDB、ZDO、ZCL 和 AF
                     │ ESP-IDF 平台接口、原生 802.15.4 路径
ESP-IDF   components/ieee802154 + components/esp_hal_ieee802154
          信道配置、帧收发、发送结果和硬件访问
```

`esp32_to_code()` 把 `espressif/esp-zigbee-lib` 2.1.1 加到固件构建依赖。`_zigbee_add_sdkconfigs()` 设置 `CONFIG_ZB_ENABLED`，Router 选 `CONFIG_ZB_ZCZR`，终端选 `CONFIG_ZB_ZED`。`ZCZR` 是 SDK 的协调器/路由器库变体。ESPHome 的 C++ 层在该分支把 `device_type` 设为 Router，YAML 没有建立协调器网络的角色选项。启用 Wi-Fi 时，生成代码还会引入 `esp_coex`，运行时显式调用 `esp_coex_wifi_i154_enable()`。校验逻辑禁止同时配置 Wi-Fi AP，并在 Router 开 Wi-Fi 时提示无线共存可能影响收包。[ESPHome 构建设置](https://github.com/esphome/esphome/blob/70d7e164ef724ebf64977ab12ce224071f441c6b/esphome/components/zigbee/zigbee_esp32.py) · [SDK Kconfig](https://github.com/espressif/esp-zigbee-sdk/blob/9787e9b2727afbc67923f6f55d407a441cc45e29/components/esp-zigbee-lib/Kconfig)

ESP Zigbee SDK 2.x 切换到 Espressif 的协议栈实现，旧工程常见的 `esp_zb_*` 可在兼容头中看到。这篇里讲的 `esp_zigbee_init()`、`esp_zigbee_start()` 和 `esp_zigbee_lock_acquire()` 是 SDK 平台接口，`ezb_bdb_*`、`ezb_af_*`、`ezb_zcl_*` 则是协议栈与数据模型接口。仓库的 `CMakeLists.txt` 用 `add_prebuilt_library()` 链接 `libesp-zigbee`、按设备角色选的 `libesp-zigbee-core`，以及按 radio mode 选的 `libesp-zigbee-idf`。能从公开代码核对的是组件如何调用这些接口、它们的参数与回调契约，以及驱动侧如何收发帧。NWK、APS、ZCL 的核心处理在静态库里。[SDK v2 迁移指南](https://github.com/espressif/esp-zigbee-sdk/blob/9787e9b2727afbc67923f6f55d407a441cc45e29/docs/en/migration-guide/v2.x/overview.rst) · [SDK CMakeLists](https://github.com/espressif/esp-zigbee-sdk/blob/9787e9b2727afbc67923f6f55d407a441cc45e29/components/esp-zigbee-lib/CMakeLists.txt)

向下看，ESPHome 此处选 `ESP_ZIGBEE_RADIO_MODE_NATIVE`。以 C6 为例，ESP-IDF 的 `esp_ieee802154.c` 提供 `esp_ieee802154_set_channel()`、`esp_ieee802154_transmit(frame, cca)`、`esp_ieee802154_receive()` 等接口，并定义 `*_receive_done`、`*_transmit_done` 等驱动回调。`driver/esp_ieee802154_dev.c` 处理具体收发状态和硬件事件，`esp_hal_ieee802154/esp32c6` 提供芯片的底层寄存器接口。温度的比例换算和 endpoint 选择在帧进入这些接口之前就已经完成。[ESP-IDF 802.15.4 驱动](https://github.com/espressif/esp-idf/tree/051e4c4eb20346e043cdd47bc388fde75ff8af63/components/ieee802154) · [ESP32-C6 HAL](https://github.com/espressif/esp-idf/tree/051e4c4eb20346e043cdd47bc388fde75ff8af63/components/esp_hal_ieee802154/esp32c6)

### 5.2 组件启动和 BDB 状态机

`ZigbeeComponent::setup()` 选原生 radio，用分区名 `nvs` 为 SDK 指定运行时存储，然后调用 `esp_zigbee_init()`。生成分区表时另外添加了 `zb_fct`（`data,fat`，`0x1000` 字节），自定义 CSV 也会检查该项。终端的配置里有 `EZB_NWK_ED_TIMEOUT_64MIN`，另有独立的 `keep_alive_`，ESPHome 默认 `3000 ms`，可以用 `polling_interval` 改。`sleepy: true` 时关闭空闲接收。Router 分支则将最大子设备数设为 `10`。源码还设置了覆盖信道 `11–26` 的 `0x07FFF800` 主扫描掩码。[ESPHome 启动与角色配置](https://github.com/esphome/esphome/blob/70d7e164ef724ebf64977ab12ce224071f441c6b/esphome/components/zigbee/zigbee_esp32.cpp) · [SDK 平台接口](https://github.com/espressif/esp-zigbee-sdk/blob/9787e9b2727afbc67923f6f55d407a441cc45e29/components/esp-zigbee-lib/include/esp_zigbee.h)

注册 BDB 应用信号和 ZCL action 回调后，组件开一个 FreeRTOS 任务 `Zigbee_main`。任务依次完成 `register_device()`、`esp_zigbee_start(false)`，再调用 `esp_zigbee_launch_mainloop()`。`false` 对应 no-autostart，ESPHome 用信号回调显式推进 BDB 流程。

```text
SKIP_STARTUP
  ├─ started_ = true，通知 ESPHome 主循环触发 on_start
  └─ BDB INITIALIZATION
       └─ DEVICE_FIRST_START / DEVICE_REBOOT 成功
            ├─ 新设备 → BDB NETWORK_STEERING → STEERING 成功
            └─ 已有网络状态 → 直接进入组件的 joined 路径
                                     ↓
                      joined_ = true，通知主循环触发 on_join
```

`on_start` 在栈准备完毕后触发，早于新设备入网。`on_join` 在首次 steering 成功或已有网络状态恢复时由 ESPHome 主循环调用，`x` 表示此次走的是不是 factory-new 路径。`STEERING` 失败且重试计数小于 `10` 时，组件以 `1` 秒间隔安排下一次尝试，达到阈值后改成 `600` 秒。`zigbee.factory_reset` 会清掉 Zigbee 配网状态。已入网时，它先走 `ezb_bdb_reset_via_local_action()` 并处理离网信号，其他情况下调用 `esp_zigbee_factory_reset()` 触发复位。

父链路丢包也有单独的处理。`on_parent_link_failure_()` 先把过长的轮询间隔临时缩短至 `3` 秒，把短时间内的重试合并计数。源码要求至少 `4` 次有效失败，首末失败跨越至少 `6` 秒，才用带 `rejoin = true` 的 leave 请求触发重入网。两个轮询间隔内没有新的有效失败，则结束这一轮失败计数并恢复原间隔。短暂的射频忙碌因此可以从一次或几次失败中自行恢复。[父链路恢复实现](https://github.com/esphome/esphome/blob/70d7e164ef724ebf64977ab12ce224071f441c6b/esphome/components/zigbee/zigbee_esp32.cpp#L166)

## 六、顺着温度值走一遍发送路径

### 6.1 为什么更新属性和发包分成两步

模板传感器调用 `publish_state()` 后，`ZigbeeAttribute::connect<int16_t>()` 注册的状态回调拿到温度，调用 `scale_value_<int16_t>(value, 100)`。函数先检查 NaN 和范围，再用 `lroundf()` 转成整数。温度的 NaN 或超出 `INT16` 能表示的范围时，使用有符号最小值作为无效标记。这和前面看到的 `0x8000` 对得上。

`set_attr()` 先把值放进属性对象自己的存储，置 `set_attr_requested_` 并启用组件的 `loop()`。主循环看到挂起的更新后，经 `set_attr_internal()` 检查 Zigbee 是否已启动，尝试取得协议栈锁，最后调用 `ezb_zcl_set_attr_value()` 改栈里的属性。这个本地 API 的最后一个参数是 `check_access`。ESPHome 传入 `false`，让传感器固件能更新对远程客户端只读的 `MeasuredValue`。暂时拿不到锁就保留挂起标志，后续循环再试。待写数据只有一份，循环处理之前连续写入的值会以最后一次为准。数据成功写到协议栈后，网关发 `Read Attributes` 就能读到当前值，主动报告走单独的一条路径。[属性与实体连接](https://github.com/esphome/esphome/blob/70d7e164ef724ebf64977ab12ce224071f441c6b/esphome/components/zigbee/zigbee_attribute_esp32.h) · [写属性和主动报告](https://github.com/esphome/esphome/blob/70d7e164ef724ebf64977ab12ce224071f441c6b/esphome/components/zigbee/zigbee_attribute_base_esp32.cpp)

```text
publish_state(23.45f)
  → 实体状态回调，定点换算为 int16_t(2345)
  → 标记 set_attr_requested_
  → ESPHome 主循环拿 Zigbee lock
  → ezb_zcl_set_attr_value(ep=1, cluster=0x0402, attr=0x0000, ...)
  → Zigbee SDK 更新本地属性
       ├─ 收到读取请求时，用当前值构造 Read Attributes Response
       ├─ 满足栈内上报条件时，根据绑定发送 Report Attributes
       └─ ESPHome 发起主动报告时，按应用指定的目标发送 Report Attributes
```

### 6.2 `report: default`、`enable`、`force` 有什么差别

| YAML | 当前 ESP32 实现 |
| --- | --- |
| `report: default` 或省略 | 保留 SDK 的常规上报路径，由网关配置的 reporting 参数和绑定决定上报行为。`zigbee.report` 动作会跳过这个属性 |
| `report: enable` | 允许 `zigbee.report` 动作对这个属性发起主动报告。状态回调仍照常更新本地属性 |
| `report: force` | 也允许 `zigbee.report`，并在处理挂起的属性写入时尝试主动报告 |

旧写法 `coordinator` 在这个提交里会给出弃用提示，行为等同于 `default`。`zigbee.report` 调用 `ZigbeeComponent::report()`，遍历已连接的属性和实体适配对象，由每个对象检查自己的 `report_enabled`。主动报告要等设备已入网，尚未入网时保留请求，入网后由回调唤醒组件的 `loop()`。[上报调度实现](https://github.com/esphome/esphome/blob/70d7e164ef724ebf64977ab12ce224071f441c6b/esphome/components/zigbee/zigbee_entity_base_esp32.cpp)

细节在 `ZigbeeAttributeBase::report_internal()`。它用 `ezb_zcl_report_attr_cmd_req()` 构造一条 server → client 的 `Report Attributes`，**把目标短地址设为 `0x0000`，目标 endpoint 固定为 `1`**。源 endpoint、cluster 和 attribute 来自对象本身。这条主动报告直接发给协调器，绑定和 Configure Reporting 管的是另一条由 SDK 调度的路径。SDK 的同名 API 也能传 `EZB_ADDR_MODE_NONE` 走绑定查询。对照两段代码，就知道为什么设备开了 `force` 后，抓包仍有必要区分每条报告的目的 endpoint。[ESPHome 主动报告](https://github.com/esphome/esphome/blob/70d7e164ef724ebf64977ab12ce224071f441c6b/esphome/components/zigbee/zigbee_attribute_base_esp32.cpp) · [SDK 温度传感器示例](https://github.com/espressif/esp-zigbee-sdk/blob/9787e9b2727afbc67923f6f55d407a441cc45e29/examples/home_automation_devices/temperature_sensor/main/temperature_sensor.c)

想在固定温度的例子里观察由 ESPHome 主动发送的路径，可以把温度实体改成 `report: force`。保持 `default` 时，固定值通常只在首次有效上报或最大报告间隔到期时出现，具体取决于实际配置。示例的 `update_interval: 5s` 只决定模板传感器多久计算一次。

## 七、沿着网关命令走回 ESPHome

### 7.1 `On` 命令进来以后，为什么收到的是属性回调

网关控制示例中的开关时，会向设备 endpoint `2` 的 On/Off cluster（`0x0006`）发应用命令。下面这三个字节就是一种 `On` 帧的 ZCL 部分。`0x01` 帧控制表示 cluster-specific、client → server，`0x31` 是举例用的 TSN，最后的 `0x01` 是 On 命令，没有额外的命令负载。

```text
01 31 01
```

协议栈的 On/Off server 处理命令并更新 `OnOff` 属性。ESPHome 注册的 `zb_action_handler()` 收到的是 `EZB_ZCL_CORE_SET_ATTR_VALUE_CB_ID`，消息里已经有目标 endpoint、cluster、role 和属性值。SDK 自带的 `on_off_light` 示例在这个回调里直接调用 `light_driver_set_power()`。ESPHome 的 switch 还可能触发其他组件和自动化，所以它先把事件转交给自己的主循环。[SDK On/Off 灯示例](https://github.com/espressif/esp-zigbee-sdk/blob/9787e9b2727afbc67923f6f55d407a441cc45e29/examples/home_automation_devices/on_off_light/main/on_off_light.c#L116)

```text
网关 → APS(dst_ep=2, cluster=0x0006) → ZCL On
     → SDK 更新 OnOff 属性 → EZB_ZCL_CORE_SET_ATTR_VALUE_CB_ID
     → zb_attribute_handler() → enqueue_zb_event()
     → ESPHome 主循环 ZigbeeComponent::loop()
     → handle_attribute_() 查找 (2, 0x0006, SERVER, 0x0000)
     → ZigbeeAttribute::on_value() → Switch::control(true)
     → ESPHome switch 发布状态 → 回写属性，供网关读取或接收报告
```

### 7.2 Zigbee 任务和 ESPHome 主循环怎么交接

SDK 回调提供的属性值指针只在回调执行期间有效。`ZBEvent` 会先复制元数据，把最多 `4` 字节的值内嵌在事件中，更大的值分配缓冲区拷贝。Zigbee 任务是队列的单生产者，ESPHome 主循环是单消费者。`LockFreeQueue<ZBEvent, 32>` 是环形队列，可放 `31` 个事件，对象池配同样多的槽位。池空时记录丢弃数，主循环处理完会把事件还回池里，并在有丢弃时打出日志。[事件数据的所有权](https://github.com/esphome/esphome/blob/70d7e164ef724ebf64977ab12ce224071f441c6b/esphome/components/zigbee/zigbee_event_esp32.h) · [队列和池容量](https://github.com/esphome/esphome/blob/70d7e164ef724ebf64977ab12ce224071f441c6b/esphome/components/zigbee/zigbee_esp32.h)

这一来一回的关键是执行上下文。Zigbee 回调中复制数据、唤醒 ESPHome 循环，`Switch::control()` 和实体自动化在主循环执行。主循环再调用运行中的 SDK 改属性时，要先拿 `esp_zigbee_lock_acquire()`。如果在实物上看到了 ZCL 成功响应，还要等 ESPHome 处理事件并观察实体或继电器的实际状态，才能确认整个链条走完。[接收与分发实现](https://github.com/esphome/esphome/blob/70d7e164ef724ebf64977ab12ce224071f441c6b/esphome/components/zigbee/zigbee_esp32.cpp#L250) · [SDK 锁契约](https://github.com/espressif/esp-zigbee-sdk/blob/9787e9b2727afbc67923f6f55d407a441cc45e29/components/esp-zigbee-lib/include/esp_zigbee.h#L187)

### 7.3 `number` 和时间同步也是同一套机制

`number` 用 Analog Output（`0x000D`）暴露可写的 `PresentValue`。`ZigbeeNumber::setup()` 还会把 ESPHome number 的最小值、最大值和步长注册为相应的 ZCL 属性。收到远程更新时，`on_value()` 通过 `make_call()` 把值交给 number。若这次调用同步发布同一个值，`synchronizing_from_zigbee_` 会跳过重复写回，`force` 所需的报告仍会请求。灯光的 ESP32 适配在本文对应提交里还是占位，`add_light()` 不会把 ESPHome `light` 实体生成一个 Zigbee 灯。[ESPHome number 适配](https://github.com/esphome/esphome/blob/70d7e164ef724ebf64977ab12ce224071f441c6b/esphome/components/zigbee/zigbee_number_esp32.cpp) · [light 代码生成入口](https://github.com/esphome/esphome/blob/70d7e164ef724ebf64977ab12ce224071f441c6b/esphome/components/zigbee/zigbee_esp32.py#L574)

`time` 选用 `platform: zigbee` 会让第一个 endpoint 同时带 Time（`0x000A`）client 和 server。ESP32 后端在启动后注册 Time server 接口，入网后和之后的定期更新中调用 `ezb_zcl_time_server_synchronize_time()`。ZCL UTCTime 从 `2000-01-01 00:00:00 UTC` 起计秒，和 Unix 时间相差 `946684800` 秒。SDK 回调提供时间后，ESPHome 通过 `defer()` 切回主循环再同步系统时钟。[ESPHome Zigbee 时间组件](https://esphome.io/components/time/zigbee/) · [ESP32 时间实现](https://github.com/esphome/esphome/blob/70d7e164ef724ebf64977ab12ce224071f441c6b/esphome/components/zigbee/time/zigbee_time_esp32.cpp)

## 八、遇到问题时从哪一层查

| 现象 | 先确认哪一层 | 在日志、描述符或抓包里看什么 |
| --- | --- | --- |
| 只有 `on_start`，设备始终没出现 | BDB / 入网 | `STEERING` 状态、permit join、工作信道。已有配网状态的设备还要确认它在恢复哪张网 |
| 入网成功，网关里少一个实体 | ZDO / endpoint 描述符 | `Active_EP_rsp` 和 `Simple_Desc_rsp`，核对 endpoint、Device ID、cluster 与方向。再看 ZHA 或 Z2M 的实体识别规则 |
| 网关读得到温度，长期收不到推送 | ZCL reporting / APS 绑定 | 先核对属性的 reportable 权限，再查 Configure Reporting 的返回状态、间隔、阈值和绑定目标。手动报告另查是否发到了 `0x0000` / endpoint `1` |
| 上报有数据，网关温度差了 100 倍 | ZCL 数据表示 | 看 `0x29` 是否按有符号小端解释，应用端是否乘了 `0.01`，以及有没有把 `0x8000` 当成温度 |
| 网关发得出 `On`，实际开关没动作 | 应用命令 / ESPHome 事件 | 核对目的 endpoint 上有没有 On/Off server、`SetAttributeValue` 日志是否出现，以及主循环有没有记录事件队列溢出 |
| 电池设备读取或控制偶尔超时 | 父子链路 / 轮询 | 看它是不是 sleepy、轮询周期多长、父节点有没有缓存待发数据，以及连续父链路失败是否触发 rejoin |

再看到一次 `23.45 °C` 上报，可以顺着四个地方核对。先确认网关发现了温度 endpoint，再读 `0x0402/0x0000` 验证本地属性已经写入。读值正确之后，查上报配置和目的地，最后看收到的 `29 09` 有没有按 `INT16 × 0.01` 解码。按这个顺序，能把“设备已经入网”“属性已经更新”和“网关已经收到报告”落到不同的报文或日志上。
