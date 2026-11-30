# 15 — Zigbee R23 (network_coordinator / light_bulb / light_switch)

Seeed XIAO nRF54LM20B 的 Zigbee R23 示例，移植自 Seeed wiki
[*XIAO nRF54L15 Zigbee*](https://wiki.seeedstudio.com/cn/xiao_nrf54l15_zigbee/)
对应的 [StarSphere-1024/XIAO_nRF54L15_Zigbee_Examples](https://github.com/StarSphere-1024/XIAO_nRF54L15_Zigbee_Examples)，
并把板级目标从 `xiao_nrf54l15/nrf54l15/cpuapp` 适配到 `xiao_nrf54lm20b/nrf54lm20b/cpuapp`。

三个示例组成一个完整的 Zigbee 3.0 网络，刷到三块板子上即可演示"开关控制灯泡"：

| 示例 | ZB 角色 | 作用 |
|---|---|---|
| `network_coordinator` | Coordinator (ZC) | 建立并管理 Zigbee 网络，先上电 |
| `light_bulb` | Router (ZR) | 可调光灯泡（PWM 红色 LED 模拟亮度），加入网络后被控 |
| `light_switch` | End Device (ZED) | 灯开关，加入网络并绑定灯泡后用 B0 按键控制 |

这是一个 **NCS (`west`) 项目**，和 `12_NFC` / `13_matter` 一样，**不是** PlatformIO 工程——
Zigbee R23 协议栈由 NCS 的 *Zigbee R23 nRF Connect* 插件提供，PIO 的 Zephyr 包不含 ZBOSS。

## LM20B 相对 L15 的适配要点

上游仓库已经为 `xiao_nrf54l15` 做了板级适配（单按键 toggle、`DK_LED1`/`DK_BTN1`、
`pwm_led3` 等）。LM20B 复用了同一套单按键行为，差异集中在板级文件：

| 项 | L15 DK overlay | LM20B overlay/conf |
|---|---|---|
| 控制台 | `uart20`（外接 USB-UART 桥） | `cdc_acm_uart`（板载 USB CDC-ACM）→ 需在 board conf 开 USB device 栈 |
| Zigbee 计时器 | `ncs,zigbee-timer = &timer20` | 同上，overlay 里设 |
| 调光 PWM LED | overlay 自建 `pwm_led3`（`&pwm20 ch1`, P1.07） | 板 DTS 已有 `pwm_led0/1/2`（蓝/红/绿，`&pwm20 ch0/1/2`，共阳反相），`main.c` 选 `pwm_led1`（红） |
| RGB LED / 按键 | overlay 自建 | 板 DTS 已有 `gpio-leds`（红 gpio1.22 / 蓝 gpio1.23 / 绿 gpio1.24）+ `button0` = B0 (gpio0.09) |
| RRAM/SRAM | overlay 改 `reg` 还原全量空间 | **不**改——LM20B 板 DTS 自带 RRAM 分区表（mcuboot/slot0/slot1/storage），覆盖会破坏分区 |
| LF 时钟 | coordinator 板 conf 用内部 RC | LM20B 有外部 32 kHz 晶振 + 16 pF 内部负载电容，board conf 留 LFXO 默认 |

每个示例新增两个 LM20B 板级文件：

- `boards/xiao_nrf54lm20b_nrf54lm20b_cpuapp.overlay` — `ncs,zigbee-timer = &timer20` + `&timer20 { status = "okay"; }`，并追加两个 ZBOSS 固定分区 `zboss_nvram`(32 KB) / `zboss_product_config`(4 KB)（LM20B 禁用 Partition Manager，ZBOSS 固定分区模式必需）
- `boards/xiao_nrf54lm20b_nrf54lm20b_cpuapp.conf` — USB CDC-ACM 控制台栈（`USB_DEVICE_STACK_NEXT` / `CDC_ACM_SERIAL_INITIALIZE_AT_BOOT` / `UART_LINE_CTRL` / `LOG_BACKEND_UART`），配置参照 `examples/13_matter/coprocessor_1`

`src/main.c` 里的 `#if defined(CONFIG_BOARD_XIAO_NRF54L15)` 分支全部扩展为
`|| defined(CONFIG_BOARD_XIAO_NRF54LM20B)`，让 LM20B 走同一套单按键 toggle / 应用运行时长按 B0 出厂复位逻辑。

## 引脚映射（LM20B）

| 功能 | 引脚 | devicetree 节点 |
|---|---|---|
| B0 按键（toggle / 出厂复位 / identify） | P0.09 | `button0` (`sw0`) |
| 红色 LED（网络状态 / identify / 调光灯泡） | P1.22 (GPIO) / P1.22 (PWM ch1) | `red_led` (`led1`) / `pwm_led1` |
| 蓝色 LED | P1.23 | `blue_led` (`led0`) |
| 绿色 LED | P1.24 | `green_led` (`led2`) |
| 控制台 / 日志 | USB CDC-ACM | `cdc_acm_uart` |
| IEEE 802.15.4 radio | — | `&ieee802154` |

> RGB LED 为共阳极（active-low）。`pwm-leds` 节点用 `PWM_POLARITY_INVERTED`，
> 因此 `light_bulb_set_brightness()` 里 `brightness=255 → pulse=period → 全亮`，
> 与 L15 行为一致，无需在应用层翻转。

## 前置条件

1. **nRF Connect SDK**——版本需支持 `xiao_nrf54lm20b` 板（与 `13_matter` 用的 NCS 版本相同）。在 VS Code 的 NCS 扩展里确认板目标 `xiao_nrf54lm20b/nrf54lm20b/cpuapp` 可选。
2. **Zigbee R23 add-on 插件**——NCS 扩展 → *Create a new application* → *Browse nRF Connect SDK Add-on Index* → 搜 "R23" → 安装 *Zigbee R23 nRF Connect*。这一步会提供 `CONFIG_ZIGBEE_ADD_ON`、ZBOSS API 和 `zb_mem_config_*`。
3. `west`、`nrfutil`（`pip install nrfutil` 或独立版）。

## 构建

`xiao_nrf54lm20b` 板不在上游 NCS 里，来自 Seeed 的 `platform-seeedboards` 仓库，需要通过
`-DBOARD_ROOT` 挂载（注意是嵌套的 `zephyr/nrf`，不是 `zephyr/`）；ZBOSS 由 Zigbee R23 add-on
（`ncs-zigbee`）提供，通过 `-DZEPHYR_EXTRA_MODULES` 挂载。仓库根提供一键脚本
`NCS/zb_build.sh`（内含本机路径，按需改）：

```bash
# 协调器
NCS/zb_build.sh coordinator   # -> /tmp/zb_build/coordinator

# 灯泡
NCS/zb_build.sh bulb          # -> /tmp/zb_build/bulb

# 灯开关
NCS/zb_build.sh switch        # -> /tmp/zb_build/switch
```

等价的裸命令（在 NCS 工作区根目录执行）：

```bash
cd /opt/nordic/ncs/v3.4.2   # west 顶层
BOARD_ROOT=/Users/li/Documents/NRF/platform-seeedboards/zephyr/nrf
ADDON=/Users/li/Documents/NRF/ncs-zigbee

west build -b xiao_nrf54lm20b/nrf54lm20b/cpuapp \
  -d /tmp/zb_build/coordinator -p always \
  examples/15_zigbee/network_coordinator \
  -- -DBOARD_ROOT="$BOARD_ROOT" -DZEPHYR_EXTRA_MODULES="$ADDON"
```

三个示例都启用 `sysbuild`（`sample.yaml` 里 `sysbuild: true`），构建产物是
`zephyr.signed.bin` + `dfu_application.zip`（不是 `merged.hex`）。烧录用的是
`zephyr.signed.bin`，走 USB DFU（MCUboot firmware-updater，只刷 application slot）。

## 烧录

XIAO nRF54LM20B 走 **MCUboot serial-recovery DFU**（不是 BOSSA，1200 baud 软触发无效），
产物是应用镜像 `zephyr.signed.bin`：

1. 进入 DFU：按住 **B0** (P0.09) → 按一下 **RST** → 松开 **B0**。板子以 USB
   VID `2886` PID `0x0013` 枚举为 MCUboot serial recovery。
2. 用 `nrfutil mcu-manager serial` 上传应用镜像（`mcu-manager` 会识别当前 inactive slot 并写入）：

```bash
nrfutil mcu-manager serial --serial-port /dev/cu.usbmodemXXXX \
  image-upload --firmware /tmp/zb_build/coordinator/zephyr/zephyr.signed.bin --timeout 60
```

3. 上传完成后**手动按一下 RST** 启动应用（不要用 `nrfutil serial reset`，它会让 USB CDC 串口消失）。
   若 USB CDC 串口没立刻出现，再按一次 RST；应用在 boot 时拉起 CDC。

> 镜像必须**签名**（`zephyr.signed.bin` 已由 KMU/PURE 签名）。DFU 上传写入的是 inactive slot，
> 首次烧录后需 RST 让 MCUboot 交换并运行；复刷同一版本前请确认版本号递增（sysbuild 默认已处理）。
> `nrfutil` 若不在 PATH，用本机独立版并 `export NRFUTIL_HOME=...`，见 `NCS/zb_build.sh` 顶部注释。

## 组网步骤

按顺序上电，让网络逐级形成：

1. **协调器**上电 → 自动 steering，开始允许设备加入（绿灯/红 LED 亮指示 steering 期间）。
2. **灯泡**上电 → 自动加入网络，加入后短按 B0 进入 identify（找绑定），与开关绑定。
3. **灯开关**上电 → 自动加入网络并发现灯泡；绑定后：
   - 短按 B0：toggle 灯泡开/关
   - 长按 B0：调光（亮度渐变）
   - 应用运行时长按 B0 约 5 秒：出厂复位（清 Zigbee 持久存储）

> 不要用“按住 B0 再按 RST”做 Zigbee 出厂复位；这会进入 MCUboot DFU（PID
> `0x0013`），应用根本不会运行。若已经进入 DFU，只需松开 B0、单按一次 RST。

出厂复位后需重新组网。若设备加入不到网络，让三块板先正常启动，再分别长按 B0
约 5 秒清除旧网；随后先启动协调器，看到 `Permit join OPEN` 后再启动灯泡和开关。
协调器网络已建立但入网窗口关闭时，短按协调器 B0 会重新开放入网。

## 文件清单（LM20B 新增 / 修改）

每个示例目录下：

```
boards/
  xiao_nrf54lm20b_nrf54lm20b_cpuapp.overlay   # 新增：Zigbee timer chosen
  xiao_nrf54lm20b_nrf54lm20b_cpuapp.conf      # 新增：USB CDC 控制台（light_switch/network_coordinator/light_bulb）
src/main.c                                     # 修改：L15 板宏分支扩展覆盖 LM20B；light_bulb 的 PWM 节点按板选 pwm_led1
sample.yaml                                    # 修改：platform_allow / integration_platforms 加入 xiao_nrf54lm20b/nrf54lm20b/cpuapp
```

其余文件（`CMakeLists.txt`、`prj.conf`、`Kconfig.sysbuild`、`include/`、`sysbuild/`、`snippets/`）保持上游原样。
