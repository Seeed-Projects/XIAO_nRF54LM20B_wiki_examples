# XIAO nRF54LM20B Zigbee R23：协调器、灯泡与开关复现指南

本文记录如何在三块 Seeed Studio XIAO nRF54LM20B 上复现 nRF54L15 Zigbee
示例，实现一个由协调器、可调光灯泡和无线开关组成的 Zigbee 网络。内容以
2026-11-27 在本仓库中的实际移植、构建、USB DFU 烧录和串口联调结果为准。

参考资料：

- [Seeed Studio XIAO nRF54L15 Zigbee 教程](https://wiki.seeedstudio.com/xiao_nrf54l15_zigbee/)
- [nRF54L15 原始示例仓库](https://github.com/StarSphere-1024/XIAO_nRF54L15_Zigbee_Examples)
- 本项目的[简要说明](README.md)和[命令速查](USAGE_zh.md)

## 1. 最终效果

三块板分别运行三个固件：

| 源码目录 | Zigbee 角色 | 功能 | Zigbee 端点 |
|---|---|---|---:|
| `network_coordinator` | Coordinator（ZC） | 建网、分配地址、允许设备加入 | 10 |
| `light_bulb` | Router（ZR） | 接收 On/Off、Level Control 命令，PWM 模拟灯泡 | 10 |
| `light_switch` | End Device（ZED） | 搜索灯泡，B0 控制开关和亮度 | 1 |

三块板之间不接信号线。每块板只需要 USB 供电和串口日志，Zigbee 数据通过
2.4 GHz IEEE 802.15.4 无线传输。本项目固定使用 Zigbee 信道 16。

```mermaid
flowchart LR
    PC[电脑 / USB 供电与串口] --> ZC[协调器 ZC]
    PC --> ZR[灯泡 ZR]
    PC --> ZED[开关 ZED]
    ZC <-->|Zigbee 信道 16| ZR
    ZC <-->|Zigbee 信道 16| ZED
    ZED -->|On/Off 与 Level Control| ZR
```

建议首次调试时三块板相距约 0.5～1 米。距离太远会降低入网成功率，紧贴在一起
也没有必要。

## 2. 本次验证环境

| 项目 | 版本或路径 |
|---|---|
| 操作系统 | macOS |
| nRF Connect SDK | `/opt/nordic/ncs/v3.4.2` |
| Zephyr | 4.4.2（NCS v3.4.2 自带） |
| Zigbee add-on | `/Users/li/Documents/NRF/ncs-zigbee` |
| add-on 版本 | v1.4.0，ZBOSS 4.2.2.5 |
| Seeed BOARD_ROOT | `/Users/li/Documents/NRF/platform-seeedboards/zephyr/nrf` |
| 板目标 | `xiao_nrf54lm20b/nrf54lm20b/cpuapp` |
| 工程目录 | `examples/15_zigbee` |

这是 nRF Connect SDK/Zephyr 工程，不是 Arduino 或 PlatformIO 工程。ZBOSS 和
Zigbee R23 API 来自 `ncs-zigbee` add-on。

## 3. 从 nRF54L15 移植到 nRF54LM20B

原示例的 Zigbee 应用层可以继续使用，主要修改板级适配。

### 3.1 板目标与配置文件

三个角色均增加以下 LM20B 文件：

```text
boards/xiao_nrf54lm20b_nrf54lm20b_cpuapp.conf
boards/xiao_nrf54lm20b_nrf54lm20b_cpuapp.overlay
```

`sample.yaml` 中也加入：

```text
xiao_nrf54lm20b/nrf54lm20b/cpuapp
```

应用源码里原先只针对 `CONFIG_BOARD_XIAO_NRF54L15` 的单按键、LED 和 PWM 分支，
扩展为同时支持 `CONFIG_BOARD_XIAO_NRF54LM20B`。

### 3.2 USB CDC-ACM 控制台

LM20B 的应用日志通过板载 USB CDC-ACM 输出。板级 `.conf` 启用：

```ini
CONFIG_USB_DEVICE_STACK_NEXT=y
CONFIG_CDC_ACM_SERIAL_INITIALIZE_AT_BOOT=y
CONFIG_UART_LINE_CTRL=y
CONFIG_LOG=y
CONFIG_LOG_BACKEND_UART=y
```

应用运行时 USB VID:PID 为 `2886:8013`，DFU 模式为 `2886:0013`。

### 3.3 Zigbee 定时器

三个 overlay 都把 `timer20` 交给 Zigbee 协议栈：

```dts
/ {
    chosen {
        ncs,zigbee-timer = &timer20;
    };
};

&timer20 {
    status = "okay";
};
```

### 3.4 ZBOSS 持久化分区

LM20B 使用固定 RRAM 分区，ZBOSS 需要额外的 NVRAM 和生产配置分区：

| 分区 | 地址 | 大小 |
|---|---:|---:|
| `storage` | `0x1e1000` | 16 KB |
| `zboss_nvram` | `0x1e5000` | 32 KB |
| `zboss_product_config` | `0x1ed000` | 4 KB |

三段空间不重叠。不要照搬 nRF54L15 overlay 中修改整个 RRAM `reg` 的写法，否则
可能破坏 LM20B 自带的 MCUboot、slot0、slot1 和 storage 布局。

### 3.5 禁用未使用的 IMU

Zigbee 示例不使用板载 LSM6DS3TR-C。板级 DTS 默认启用传感器时，未供电或未响应的
IMU 会在启动早期打印：

```text
E: Failed to initialize chip
```

这条日志来自 IMU 驱动，不是 Zigbee 射频。三个 overlay 已显式禁用它：

```dts
&lsm6ds3tr_c {
    status = "disabled";
};
```

当日志已经出现 `I: Zigbee radio initialized` 时，IEEE 802.15.4 射频初始化实际上
已经成功。

### 3.6 灯泡 PWM 与按键

LM20B 板级 DTS 已定义 RGB LED 和 PWM 通道：

| 功能 | LM20B 引脚/节点 |
|---|---|
| B0 | P0.09，`button0` / `sw0` |
| 红色 LED | P1.22，`red_led` / `pwm_led1` |
| 蓝色 LED | P1.23，`blue_led` / `pwm_led0` |
| 绿色 LED | P1.24，`green_led` / `pwm_led2` |

灯泡应用使用 `pwm_led1` 模拟可调光负载。RGB LED 是共阳极、低电平有效，PWM 节点
已经配置反相极性，应用层不需要再次反转亮度。

不同板级文件或硬件批次的颜色映射可能看起来不同，因此排障时应以串口日志为主，
不要只根据红、蓝、绿灯判断组网成败。灯泡同时亮两种颜色通常表示网络状态灯和
PWM 灯泡通道同时处于开启状态。

## 4. 构建固件

### 4.1 一键构建

仓库根目录的 `NCS/zb_build.sh` 已设置本机 NCS、工具链、BOARD_ROOT 和 Zigbee
add-on 路径：

```bash
cd /Users/li/Desktop/XIAO_nRF54LM20B_example

bash NCS/zb_build.sh coordinator
bash NCS/zb_build.sh bulb
bash NCS/zb_build.sh switch
```

脚本会执行 pristine sysbuild。构建输出位于 `/tmp/zb_build`：

| 角色 | 烧录镜像 |
|---|---|
| 协调器 | `/tmp/zb_build/coordinator/network_coordinator/zephyr/zephyr.signed.bin` |
| 灯泡 | `/tmp/zb_build/bulb/light_bulb/zephyr/zephyr.signed.bin` |
| 开关 | `/tmp/zb_build/switch/light_switch/zephyr/zephyr.signed.bin` |

验证三个镜像：

```bash
ls -lh \
  /tmp/zb_build/coordinator/network_coordinator/zephyr/zephyr.signed.bin \
  /tmp/zb_build/bulb/light_bulb/zephyr/zephyr.signed.bin \
  /tmp/zb_build/switch/light_switch/zephyr/zephyr.signed.bin
```

本次实测三个镜像约为 394 KB、419 KB 和 325 KB。sysbuild 也会生成
`dfu_application.zip`，但本文使用 MCUboot serial recovery 上传各角色的
`zephyr.signed.bin`。

### 4.2 等价 west 命令

需要手动构建时，必须在 NCS 工具链环境中运行 `west`：

```bash
NCS_ROOT=/opt/nordic/ncs/v3.4.2
SEEED_BOARD_ROOT=/Users/li/Documents/NRF/platform-seeedboards/zephyr/nrf
ZIGBEE_ADDON=/Users/li/Documents/NRF/ncs-zigbee
ZIGBEE_SRC=/Users/li/Desktop/XIAO_nRF54LM20B_example/examples/15_zigbee

cd "$NCS_ROOT"
west build \
  -b xiao_nrf54lm20b/nrf54lm20b/cpuapp \
  -d /tmp/zb_build/coordinator \
  -p always \
  "$ZIGBEE_SRC/network_coordinator" \
  -- \
  -DBOARD_ROOT="$SEEED_BOARD_ROOT" \
  -DZEPHYR_EXTRA_MODULES="$ZIGBEE_ADDON"
```

灯泡和开关只需替换源目录与输出目录。通常直接使用构建脚本更可靠，因为脚本还会
配置配套工具链和缓存路径。

## 5. USB DFU 烧录

### 5.1 为三块板分配角色

先给实物贴标签，避免进入 DFU 后刷错角色。本次分配如下：

| 实物 | 角色 | 常见应用态端口 |
|---|---|---|
| 有贴纸 | 协调器 | `/dev/cu.usbmodem1101` |
| 无贴纸 | 灯泡 | `/dev/cu.usbmodem1201` |
| 扩展版 | 开关 | `/dev/cu.usbmodemXX`，编号经常变化 |

串口号不是永久标识。实际操作中扩展版开关先后出现过 DFU 端口 `usbmodem16`、
应用端口 `usbmodem28` 和 `usbmodem30`。

### 5.2 手动进入 DFU

对每块板分别执行：

1. 按住 `B0/BOOT`。
2. 点按一次 `RST`。
3. 松开 `B0/BOOT`。

成功后设备进入 MCUboot serial recovery：

```text
USB Product Name: CDC ACM serial backend
VID:PID: 2886:0013
```

检查端口和 USB 状态：

```bash
ls -1 /dev/cu.usbmodem*

ioreg -p IOUSB -l -w0 \
  | rg -B 12 -A 18 'XIAO_NRF54LM20B|CDC ACM serial backend'
```

`ioreg` 以十进制显示 PID：`19` 等于 `0x0013`，`32787` 等于 `0x8013`。

### 5.3 上传三个镜像

以下端口是本次烧录时的实例，执行前必须用 `ls` 确认当前端口：

```bash
# 协调器
nrfutil mcu-manager serial \
  --serial-port /dev/cu.usbmodem1101 \
  image-upload \
  --firmware /tmp/zb_build/coordinator/network_coordinator/zephyr/zephyr.signed.bin \
  --timeout 60

# 灯泡
nrfutil mcu-manager serial \
  --serial-port /dev/cu.usbmodem1201 \
  image-upload \
  --firmware /tmp/zb_build/bulb/light_bulb/zephyr/zephyr.signed.bin \
  --timeout 60

# 开关；本次 DFU 端口为 usbmodem16，其他时候可能不同
nrfutil mcu-manager serial \
  --serial-port /dev/cu.usbmodem16 \
  image-upload \
  --firmware /tmp/zb_build/switch/light_switch/zephyr/zephyr.signed.bin \
  --timeout 60
```

三条上传命令返回码均为 0 即表示传输成功。工具不一定打印完成文本，不能因为标准
输出为空就认为失败。

### 5.4 启动新应用

上传完成后分别单按一次 `RST`，不要按住 B0。首次上传写入 inactive slot，RST 后
MCUboot 才会切换镜像并运行。应用态应重新枚举为：

```text
USB Product Name: XIAO_NRF54LM20B
VID:PID: 2886:8013
```

不要使用 `nrfutil serial reset` 代替物理 RST；在当前 USB CDC 配置下，它可能让串口
消失。如果应用串口没有重新出现，再单按一次 RST。

## 6. 首次组网

### 6.1 清除旧网络数据

ZBOSS 会把网络参数保存到 `zboss_nvram`。如果三块板以前加入过不同网络，就会出现
协调器复用旧 PAN、终端反复 rejoin 的混合状态。

正确清网方法：

1. 让应用正常运行，确认设备是 PID `0x8013`。
2. 在每块板上长按 B0 约 5 秒，分别清除 Zigbee 持久化数据。
3. 三块板都清除，不能只清其中一块。

警告：按住 B0 再按 RST 是进入 DFU，不是 Zigbee 出厂复位。如果误入 DFU，松开
B0 后单按 RST 返回应用。

### 6.2 建议启动顺序

1. 启动协调器，等待它建网并打印 `Permit join OPEN`。
2. 启动灯泡，等待 `Joined network successfully`。
3. 启动开关，等待入网并搜索灯泡。

如果协调器已经建网但允许入网窗口关闭，短按协调器 B0 会重新开放 180 秒，然后只
复位尚未入网的终端即可，不必把已入网灯泡再次复位。

## 7. 串口日志

应用日志通过 USB CDC-ACM、115200 baud 输出。单独查看某块板：

```bash
screen /dev/cu.usbmodem1101 115200
```

退出 `screen`：按 `Ctrl-A`，再按 `K`。同一个串口不要同时被多个程序打开。

### 7.1 协调器成功日志

本次实测的关键片段：

```text
I: Zigbee radio initialized
I: Starting Zigbee R23 Coordinator example
I: Board config: XIAO nRF54LM20B
I: Configured Zigbee channel: 16
I: Zigbee stack initialized
I: Top level commissioning restated
I: Permit join OPEN for 180 seconds
I: Network steering started
I: New device commissioned or rejoined (short: 0x2cac)
I: Joining period extended.
```

其中 `Permit join OPEN` 表示允许新设备加入，`New device commissioned or rejoined`
表示至少一个节点已经完成关联或重新入网。

### 7.2 灯泡成功日志

```text
I: Configured Zigbee channel: 16
I: Zigbee R23 Light Bulb example started
I: Production configuration is not present or invalid (status: -1)
I: Zigbee stack initialized
I: Device started for the first time
I: Start network steering
I: rejoin attempt #1 finished
I: Joined network successfully (Extended PAN ID: f4ce36013c4bb857, PAN ID: 0x39b6)
I: Network rejoin procedure stopped.
```

灯泡收到开关命令时：

```text
I: zcl_device_cb id 0
I: on/off attribute setting to 0
I: Set ON/OFF value: 0
I: zcl_device_cb status: 0

I: zcl_device_cb id 0
I: on/off attribute setting to 1
I: Set ON/OFF value: 1
I: zcl_device_cb status: 0
```

### 7.3 开关成功日志

本次开关第一次扫描早于协调器完成建网，因此先出现过失败；短按协调器 B0 重新开放
入网，再复位开关后成功：

```text
I: Zigbee R23 Light Switch example started
I: Zigbee stack initialized
I: rejoin attempt #0 finished
I: Joined network successfully on reboot signal (Extended PAN ID: f4ce36013c4bb857, PAN ID: 0x39b6)
I: Found bulb addr: 11436 ep: 10
```

`11436` 是十进制短地址，等于 `0x2CAC`。灯泡端点为 10。

广播 Match Descriptor 请求可能在成功响应后继续收到其他设备的“不匹配”响应，于是
又打印：

```text
I: Bulb not found, try again
```

只要前面已经出现 `Found bulb addr`，并且灯泡能收到 On/Off 命令，这条后续提示不
代表已找到的灯泡丢失。

### 7.4 本次实测网络参数

| 项 | 值 |
|---|---|
| 信道 | 16 |
| Extended PAN ID | `f4ce36013c4bb857` |
| PAN ID | `0x39b6` |
| 灯泡短地址 | `0x2CAC` |
| 灯泡端点 | 10 |

这些地址由协议栈生成，清网重建后可能变化，不应硬编码到业务逻辑。

## 8. 操作方法

组网和发现完成后：

| 操作 | 设备 | 结果 |
|---|---|---|
| 短按 B0 | 开关 | Toggle 灯泡开/关 |
| 按住 B0 | 开关 | 发送 Level Control，调节亮度 |
| 短按 B0 | 协调器 | 重新开放设备入网窗口 |
| 长按 B0 约 5 秒 | 任意角色，应用运行时 | 清除该设备 Zigbee 持久化数据 |
| 按住 B0，再点 RST | 任意角色 | 进入 MCUboot DFU，不是清网 |

验证开关控制时，同时观察灯泡 PWM LED 和灯泡串口。看到
`on/off attribute setting to 0/1` 是最可靠的端到端成功判据。

## 9. 常见日志与结论

| 日志或现象 | 结论 | 处理 |
|---|---|---|
| `I: Zigbee radio initialized` | 802.15.4 射频初始化成功 | 继续检查建网，而不是怀疑 radio |
| `E: Failed to initialize chip` | 本次来自未使用的 IMU 驱动 | overlay 禁用 `lsm6ds3tr_c` |
| `Production configuration ... status: -1` | 生产配置区为空，开发板演示常见 | 非致命，使用默认配置继续运行 |
| `Unimplemented signal (signal: 59, status: 0)` | `ZB_NWK_SIGNAL_PERMIT_JOIN_STATUS` 未被应用单独处理 | 状态 0 时不代表失败；协调器代码已增加显式处理 |
| 其他 `Unimplemented signal` 且 `status: 0` | 额外 ZBOSS 通知未单独打印 | 结合后续 Joined/Found 日志判断 |
| `Network steering was not successful (status: -1)` | 这一轮没有找到可加入网络 | 先确认协调器 Permit Join，再复位终端 |
| `rejoin attempt #N finished` 一直增加 | 设备保存了旧网络或协调器未开放 | 三块板一起清网，按协调器→灯泡→开关重来 |
| PID 为 `0x0013`，应用不启动 | 当前仍在 MCUboot DFU | 松开 B0，单按 RST |
| PID 为 `0x8013` | 应用已运行 | 从该 CDC 端口读取 115200 日志 |
| 端口号从 16 变为 28/30 | USB 重枚举正常现象 | 每次操作前重新 `ls /dev/cu.usbmodem*` |

## 10. 构建与烧录故障排查

### 找不到板目标

```text
No board named 'xiao_nrf54lm20b' found
```

确认 `BOARD_ROOT` 精确指向：

```text
/Users/li/Documents/NRF/platform-seeedboards/zephyr/nrf
```

### 找不到 ZBOSS 固定分区

```text
Devicetree must define fixed partition node zboss_nvram
```

确认当前角色使用了 LM20B overlay，并且其中存在 `zboss_nvram` 与
`zboss_product_config`。

### nrfutil 无法打开端口

确认：

1. 板已通过 B0+RST 进入 DFU。
2. PID 是 `0x0013`。
3. `screen`、`cu` 或其他串口工具已经退出。
4. 使用的是当前重新枚举后的端口号。

### 烧录成功但无法组网

依次检查：

1. 三个固件角色是否刷反。
2. 三个 `.config` 是否均为 `CONFIG_ZIGBEE_CHANNEL=16`。
3. 协调器是否打印 `Permit join OPEN`。
4. 三块板是否一起清除了旧 NVRAM。
5. 只复位未入网的终端，不要无故重置已经工作的网络。

## 11. 关键源码位置

| 内容 | 文件 |
|---|---|
| 构建入口 | `../../NCS/zb_build.sh` |
| 协调器逻辑 | `network_coordinator/src/main.c` |
| 灯泡 ZCL 与 PWM | `light_bulb/src/main.c` |
| 开关发现与控制 | `light_switch/src/main.c` |
| LM20B 板配置 | `<角色>/boards/xiao_nrf54lm20b_nrf54lm20b_cpuapp.conf` |
| LM20B timer、IMU、NVRAM 分区 | `<角色>/boards/xiao_nrf54lm20b_nrf54lm20b_cpuapp.overlay` |
| 命令速查 | `USAGE_zh.md` |

## 12. 最小复现清单

1. 准备三块 XIAO nRF54LM20B 和三根可传数据的 USB 线。
2. 构建 coordinator、bulb、switch 三个签名镜像。
3. 给三块实物贴角色标签。
4. 手动 B0+RST 进入 DFU，逐块上传对应 `zephyr.signed.bin`。
5. 每块板单按 RST 进入应用，确认 PID 从 `0x0013` 变为 `0x8013`。
6. 如有旧网络，应用运行时在三块板上分别长按 B0 约 5 秒清网。
7. 先启动协调器，确认 `Permit join OPEN`。
8. 启动灯泡，确认 `Joined network successfully`。
9. 启动开关，确认 `Joined network successfully` 和 `Found bulb addr`。
10. 短按开关 B0，确认灯泡串口出现 On/Off 属性变化。

完成第 10 步即说明从射频、组网、设备发现到 ZCL 控制的完整链路已经跑通。
