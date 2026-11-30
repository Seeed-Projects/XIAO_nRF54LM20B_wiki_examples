# XIAO nRF54LM20B Zigbee R23 使用 Wiki（指令优先）

一套可工作的 Zigbee 3.0 三件套（协调器 + 灯泡 + 开关），功能与 Seeed wiki 的
[XIAO nRF54L15 Zigbee](https://wiki.seeedstudio.com/cn/xiao_nrf54l15_zigbee/) 演示一致。
本 Wiki 以可复制的指令为主，每条指令都假定在当前机器（macOS）上可跑。

三个示例的角色与实物：

| 示例（源码目录） | ZB 角色 | 作用 |
|---|---|---|
| `network_coordinator` | Coordinator (ZC) | 建立并管理网络，第一个上电 |
| `light_bulb`        | Router (ZR) | 可调光灯泡（PWM 红 LED 模拟亮度） |
| `light_switch`      | End Device (ZED) | 灯开关，B0 短按 toggle、长按调光 |

> 三块板子发货时给的串口（本机映射，随插拔会变，以 `ls /dev/cu.usbmodem*` 最新为准）：
> `/dev/cu.usbmodem1201` 无贴纸 · `/dev/cu.usbmodem1101` 有贴纸 · `/dev/cu.usbmodem5` 扩展版。
> 角色和板子是任意绑定的，下文按"有贴纸=协调器、无贴纸=灯泡、扩展版=开关"的分配执行；换顺序也行，只需保证烧录时别张冠李戴。

---

## 1. 一次性环境准备

`xiao_nrf54lm20b` 板不在上游 NCS 里，来自 Seeed `platform-seeedboards` 仓库；Zigbee R23 协议栈来自
`ncs-zigbee` add-on。两者都已在机器上，路径如下（换机器时改这三处）：

```bash
NCS=/opt/nordic/ncs/v3.4.2                      # west 顶层工作区
BOARD_ROOT=/Users/li/Documents/NRF/platform-seeedboards/zephyr/nrf   # 注意是 zephyr/nrf，不是 zephyr/
ADDON=/Users/li/Documents/NRF/ncs-zigbee        # Zigbee R23 add-on（v1.4.0，ZBOSS 4.2.2.5）
```

验证板与 add-on 都在：

```bash
ls "$BOARD_ROOT/boards/seeed/xiao_nrf54lm20b"         # 板目录存在
ls "$ADDON/zephyr/module.yml"                         # add-on module.yml 存在
```

`nrfutil`（新版，含 `mcu-manager serial`）需在 PATH。本机若没全局安装，用它：

```bash
export NRFUTIL_HOME="$HOME/.platformio/nrfutil"
NRFUTIL="$HOME/.platformio/nrfutil/nrfutil-8.2.0-aarch64-apple-darwin/nrfutil-aarch64-apple-darwin-8.2.0/data/bin/nrfutil"
"$NRFUTIL" --version
```

---

## 2. 构建三个固件

仓库根一键脚本已封装好 BOARD_ROOT / add-on / 工具链，直接跑：

```bash
cd /Users/li/Desktop/XIAO_nRF54LM20B_example
NCS/zb_build.sh coordinator    # -> /tmp/zb_build/coordinator
NCS/zb_build.sh bulb           # -> /tmp/zb_build/bulb
NCS/zb_build.sh switch         # -> /tmp/zb_build/switch
```

构建产物（sysbuild + MCUboot firmware-updater，应用镜像在**域子目录**里，不是 `zephyr/`）：

| 固件 | 应用镜像路径（就是烧它的 bin） |
|---|---|
| 协调器 | `/tmp/zb_build/coordinator/network_coordinator/zephyr/zephyr.signed.bin` |
| 灯泡 | `/tmp/zb_build/bulb/light_bulb/zephyr/zephyr.signed.bin` |
| 开关 | `/tmp/zb_build/switch/light_switch/zephyr/zephyr.signed.bin` |

构建成功后验证三个镜像都在：

```bash
ls -la \
  /tmp/zb_build/coordinator/network_coordinator/zephyr/zephyr.signed.bin \
  /tmp/zb_build/bulb/light_bulb/zephyr/zephyr.signed.bin \
  /tmp/zb_build/switch/light_switch/zephyr/zephyr.signed.bin
```

> 每个镜像约 400 KB，远小于 slot0（1784 KB）与 DFU 上传上限。

---

## 3. 烧录（USB DFU）

XIAO nRF54LM20B 走 **MCUboot serial-recovery DFU**，产物是应用镜像 `zephyr.signed.bin`。
**不是 BOSSA**，`1200 baud` 软触发无效；进入 DFU 要硬触发。

### 3.1 进入 DFU

按住 **B0** (P0.09) → 按一下 **RST** → 松开 **B0**。正常进入后 USB 从应用态 PID `0x8013`
变为 DFU 态 PID `0x0013`（VID 都是 `2886`）。检查当前每个端口是 DFU 还是应用态：

```bash
ioreg -p IOUSB -l -w 0 | grep -E '"USB Product Name"|idProduct|IOCreator' \
  | grep -B1 -A2 -i "2886\|cu.usbmodem"
```

更简单——直接列出端口，DFU/应用之后用 `nrfutil` 行为区分（上传只对 DFU 端口有效）：

```bash
ls /dev/cu.usbmodem*
```

### 3.2 上传镜像

对每个端口，用 `nrfutil mcu-manager serial image-upload`（它会识别 inactive slot 并写入）：

```bash
# 协调器 -> 有贴纸 /dev/cu.usbmodem1101
nrfutil mcu-manager serial --serial-port /dev/cu.usbmodem1101 \
  image-upload --firmware /tmp/zb_build/coordinator/network_coordinator/zephyr/zephyr.signed.bin --timeout 60

# 灯泡 -> 无贴纸 /dev/cu.usbmodem1201
nrfutil mcu-manager serial --serial-port /dev/cu.usbmodem1201 \
  image-upload --firmware /tmp/zb_build/bulb/light_bulb/zephyr/zephyr.signed.bin --timeout 60

# 开关 -> 扩展版 /dev/cu.usbmodem5
nrfutil mcu-manager serial --serial-port /dev/cu.usbmodem5 \
  image-upload --firmware /tmp/zb_build/switch/light_switch/zephyr/zephyr.signed.bin --timeout 60
```

### 3.3 启动应用

上传完成后**手动按一下 RST** 启动应用。

> ⚠️ 不要用 `nrfutil serial reset` 软复位——它会把 USB CDC 串口干掉。
> 若 RST 后 USB CDC 串口没立刻出现，再按一次 RST；应用在 boot 时会重新拉起 CDC。
> 首次烧录后 DFU 上传写入的是 inactive slot，需 RST 让 MCUboot 交换并运行。

---

## 4. 组网演示（按顺序上电）

1. **协调器**（有贴纸）上电 → 自动 steering，指示灯指示允许加入（红/绿 LED）。
2. **灯泡**（无贴纸）上电 → 自动加入网络；加网后短按 B0 进 identify，与开关绑定。
3. **开关**（扩展版）上电 → 自动加入网络并发现灯泡。

绑定后操作：

- 短按 **B0**：toggle 灯泡开/关
- 长按 **B0**：调光（亮度渐变）
- 应用正常运行时长按 **B0** 约 5 秒：出厂复位（清 Zigbee 持久存储，需重新组网）

> “按住 B0 → 按 RST”是进入 MCUboot DFU，不是 Zigbee 出厂复位。若 USB PID
> 是 `0x0013`，松开 B0 后单按一次 RST 返回应用。

若加不进网络，让三块板都正常运行，再分别长按 B0 约 5 秒清除旧网络。之后按
协调器→灯泡→开关顺序重来；看到协调器打印 `Permit join OPEN` 后再启动终端。
若协调器已经建网但窗口关闭，短按协调器 B0 可重新开放入网。

---

## 5. 看串口日志

应用日志走 USB CDC-ACM 串口（Linux/macOS 用 `cu` 独占即可，别多个读同一个口）：

```bash
# 以协调器为例（端口是应用态的 CDC 口，不是 DFU 口）
screen /dev/cu.usbmodem1101 115200    # 退出: Ctrl-A 然后 K
# 或
cu -l /dev/cu.usbmodem1101 -s 115200  # 退出: ~.
```

> 注意：DFU 上传要用的是 DFU 态端口（PID 0x0013）；应用日志用应用态端口（PID 0x8013）。
> 同一块板在上传前/后 PID 会变，`ls /dev/cu.usbmodem*` 在 RST 前后可能重新分配。

---

## 6. 排障

| 症状 | 原因 / 处理 |
|---|---|
| `west build` 报 `No board named 'xiao_nrf54lm20b' found` | `BOARD_ROOT` 错或没传；必须是 `.../platform-seeedboards/zephyr/nrf` |
| 编译报 `Devicetree must define fixed partition node zboss_nvram` | 旧 overlay 没加 ZBOSS 分区；本 Wiki 的 overlay 已加，重新 checkout 示例即可 |
| `nrfutil ... image-upload` 卡住 / 端口打不开 | 端口不在 DFU 态（PID 不是 0x0013）；重新 B0+RST 进 DFU |
| 上传后 RST 串口消失 | 正常，CDC 由应用拉起；再按一次 RST；**别**用 `nrfutil serial reset` |
| 三块板加不进网 | 应用运行时分别长按 B0 约 5 秒清网；协调器先建网，见到 `Permit join OPEN` 后再启动灯泡和开关 |
| B0+RST 后板子不跑应用，PID 为 `0x0013` | 这是正常进入了 MCUboot DFU；松开 B0，单按 RST 返回应用 |
| 串口打开乱码 / 读不到 | 二进制流或端口被多读者瓜分；用 `cu`/`screen` 独占再试 |

---

## 7. 关键路径速查

| 项 | 值 |
|---|---|
| NCS 工作区 | `/opt/nordic/ncs/v3.4.2` |
| BOARD_ROOT | `/Users/li/Documents/NRF/platform-seeedboards/zephyr/nrf` |
| Zigbee add-on | `/Users/li/Documents/NRF/ncs-zigbee` |
| 来源示例目录 | `/Users/li/Desktop/XIAO_nRF54LM20B_example/examples/15_zigbee` |
| 一键构建 | `NCS/zb_build.sh {coordinator\|bulb\|switch}` |
| 构建输出 | `/tmp/zb_build/{coordinator\|bulb\|switch}` |
| 应用镜像 | `<输出>/<域>/zephyr/zephyr.signed.bin` |
| DFU VID:PID | `2886:0013`（应用态 `2886:8013`） |
