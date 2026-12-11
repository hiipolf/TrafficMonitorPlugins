# 上游事实调查：krisgfx9/Wireless-Device-Battery-Monitor -> TrafficMonitor 插件

- 调查日期：2026-12-09
- 调查对象：[krisgfx9/Wireless-Device-Battery-Monitor](https://github.com/krisgfx9/Wireless-Device-Battery-Monitor)（应用名 **BatteryHub**，1.1.0 起由 "Wireless Battery" 改名）
- 目标需求：把该项目的设备电量能力改造成 [zhongyang219/TrafficMonitor](https://github.com/zhongyang219/TrafficMonitor) 的插件
- 本文件只记录**事实**，不给实现建议。所有结论后附一手来源 URL。

---

## 0. 速览（TL;DR）

| 维度 | 事实 | 来源 |
|---|---|---|
| 形态 | 独立 Win32 桌面程序（EXE），**不是** TrafficMonitor 插件；自带任务栏内嵌小组件 + 托盘图标 + CLI | [README](https://github.com/krisgfx9/Wireless-Device-Battery-Monitor#display) |
| 语言/构建 | C++17 + 纯 Win32，无第三方依赖；MinGW-w64 make / build.bat / build-msvc.bat，另有 CMake 构建 | [CMakeLists.txt](https://github.com/krisgfx9/Wireless-Device-Battery-Monitor/blob/main/CMakeLists.txt) |
| 许可 | **GPL-3.0-or-later**（LICENSE 全文 35149 字节 = GPLv3） | [LICENSE](https://github.com/krisgfx9/Wireless-Device-Battery-Monitor/blob/main/LICENSE) |
| 规模 | 仓库 430 个文件 / 3.18 MB；src/ 216 文件 1.73 MB；src/drivers/ **158 个驱动文件** 1.07 MB；.cpp 259、.h 65；tests/ 112 文件 | [repo tree](https://github.com/krisgfx9/Wireless-Device-Battery-Monitor/tree/main) |
| 设备覆盖 | 约 119 行厂商设备表，覆盖 2.4G 接收器 / USB 线 / 蓝牙 / 基站 | [README#supported-devices](https://github.com/krisgfx9/Wireless-Device-Battery-Monitor#supported-devices) |
| 活跃度 | 2026-11-16 建仓，10 个 release（v1.0.0 -> v1.1.0），6.7k star / 572 fork，1707 个 open issue | [releases](https://github.com/krisgfx9/Wireless-Device-Battery-Monitor/releases) |

> **许可结论（事实陈述）**：上游为 GPL-3.0-or-later，任何"基于它"的衍生作品必须以相同许可发布并附源码；TrafficMonitor 主程序本身为 GPLv3（GitHub API 报 NOASSERTION，LICENSE 文本为 GPLv3）。**注意：本仓库 zhongyang219/TrafficMonitorPlugins 自身是 MIT**（其 LICENSE 首行为 "MIT License / Copyright (c) 2021 zhongyang219"，与上游 GPL-3.0 冲突）。把上游代码搬进 TrafficMonitor 插件意味着该插件 DLL 也是 GPL 作品，因此不适合放进本 MIT 仓库的 `Plugins/` 目录；应在独立仓库内以 GPL-3.0 发布，再向上游提交下载页条目。

---

## 1. 项目用途与工作方式

### 1.1 形态

- 它是一个**独立的 Windows 10/11 桌面应用**，可执行文件 `BatteryHub.exe`（此前叫 `WirelessBattery.exe`）。仓库 description 原文："Lightweight tray app, no vendor software needed."
  - 来源：https://github.com/krisgfx9/Wireless-Device-Battery-Monitor
  - 来源：https://github.com/krisgfx9/Wireless-Device-Battery-Monitor/blob/main/README.md
- 体积与占用："a ~350 KB app using about 2 MB of RAM. It's plain C++/Win32, with no runtime and no background service"，支持免管理员权限的 per-user 安装。
  - 来源：https://github.com/krisgfx9/Wireless-Device-Battery-Monitor/blob/main/README.md#display
- **显示形态**：
  - 默认在任务栏显示文本（图标 + 百分比，形如 "耳机图标 30% / 鼠标图标 93%"），用 Windows 图标字体绘制（不是 DLL 注入、不是覆盖层 API）。
  - 任务栏实现方式：**任务栏小组件是 `Shell_TrayWnd` 的分层子窗口（layered child window）**，放在 `TrayNotifyWnd` 左侧；Explorer 重启后重建。
    - 来源：https://github.com/krisgfx9/Wireless-Device-Battery-Monitor/blob/main/src/widget.cpp （CreateWindowExW(WS_EX_LAYERED | WS_EX_NOACTIVATE, ...)、FindWindowExW(bar, nullptr, L"TrayNotifyWnd", nullptr)）
    - 来源：https://github.com/krisgfx9/Wireless-Device-Battery-Monitor/blob/main/README.md#how-it-works
  - 可切换为**托盘图标模式**（每设备一个图标，画电量百分比或图标+电量条）。
  - 可选（实验性）**MyDockFinder** 集成：让 MyDockFinder 自己在内存里画一条 bar，再读取其系统指示器位置对齐。
- **命令行模式**（每次运行完即退出，不驻留）：`--list` / `--json` / `--text` / `--dump` / `--report` / `--demo` / `--quit`；Linux 另有 `--help`。
  - 来源：https://github.com/krisgfx9/Wireless-Device-Battery-Monitor/blob/main/README.md#command-line
- 运行时还会把当前设备状态写到 `%LOCALAPPDATA%\WirelessBattery\status.json`（退出时删除），供状态栏类工具读取。
  - 来源：https://github.com/krisgfx9/Wireless-Device-Battery-Monitor/blob/main/README.md#command-line
- 其它平台：**实验性 Linux 端口**（GTK4 + hidraw，同一套驱动，udev 规则 `linux/70-wireless-battery.rules`）；**实验性 macOS 端口**（IOKit HID 后端 + AppKit 菜单栏，PR #4262，2026-12-08 合并）。
  - 来源：https://github.com/krisgfx9/Wireless-Device-Battery-Monitor/blob/main/README.md#linux-experimental
  - 来源：https://github.com/krisgfx9/Wireless-Device-Battery-Monitor/issues/4262

### 1.2 轮询与刷新策略

- 默认**每 60 秒**刷新一次（菜单 "Check battery every" 可改）；设备插上或 PC 从睡眠唤醒时立即刷新。
  - 来源：https://github.com/krisgfx9/Wireless-Device-Battery-Monitor/blob/main/README.md#display
- `src/refresh_policy.h` 定义了"签到 / 恢复 / 到达"三种模式下的追加轮询节奏：签到后 3000/7000/15000 ms，恢复后 3000/5000/10000/15000 ms，单步最多消费 4 次设备事件唤醒。
  - 来源：https://github.com/krisgfx9/Wireless-Device-Battery-Monitor/blob/main/src/refresh_policy.h
- `src/hid_listener.cpp` 起了一个后台线程，对"push 型"collection 常开一个挂起的 `ReadFile`（OVERLAPPED），收到 HID 事件就立刻触发刷新。
  - 来源：https://github.com/krisgfx9/Wireless-Device-Battery-Monitor/blob/main/src/hid_listener.cpp
  - 来源：https://github.com/krisgfx9/Wireless-Device-Battery-Monitor/blob/main/src/hid_listener.h
- `PollAllDevices()` 的注释明确：**阻塞式**（"can take a second or two; call from a worker thread"）。
  - 来源：https://github.com/krisgfx9/Wireless-Device-Battery-Monitor/blob/main/src/devices.h

---

## 2. 能监测哪些设备类型

### 2.1 设备大类（DeviceKind 枚举）

设备种类由上游 `src/devices.h` 的 `DeviceKind` 枚举表示，取值覆盖 Other、Mouse、Headset、Keyboard、Gamepad、Phone、Microphone、Speaker；此处只记录取值，不复制上游代码。
来源：https://github.com/krisgfx9/Wireless-Device-Battery-Monitor/blob/main/src/devices.h

一个物理设备可有多块电池（左右耳塞、充电仓），见同文件的 `BatteryComponent` 结构。

### 2.2 连接方式

README "How it works" 与 `lang/_template.txt` 中出现的连接方式字符串可归纳为：
**2.4 GHz dongle / 2.4 GHz receiver / USB cable / Bluetooth / Base station / UWB base station / Wireless adapter / USB base station / BT600 adapter / Corsair receiver / Jabra Link dongle / Logitech receiver / Razer receiver**。
- 来源：https://github.com/krisgfx9/Wireless-Device-Battery-Monitor/blob/main/lang/_template.txt

### 2.3 厂商覆盖（README 设备表，约 119 个厂商/系列行）

代表性条目（含具体 VID:PID 与协议）：
- **Logitech**：Unifying / Bolt / Lightspeed / Nano 接收器上的鼠标键盘，G 系列耳机（G533/G535/G633/G635/G733/G933/G935、G PRO/G PRO X），G435（046D:0ADF），G735（046D:0AD8）；HID++ 1.0/2.0 feature discovery。
  - 来源：https://github.com/krisgfx9/Wireless-Device-Battery-Monitor/blob/main/README.md#supported-devices
- **MCHOSE（迈从）**：L7/L7 Pro/L7 Ultra、M7、A7、K7 鼠标；A5 V2 Ultra（3837:100C）、K7 Ultra（3837:1001）、K7 V2 Ultra+（3837:1014）、G3 V2（3837:4245）；A5 一代（2023:F013 等）；头戴 V9 Pro/V9 Turbo/V9 PRO/S9 PRO/G9 PRO/X9（291D:385D）；键盘 K87 V3（3837:1015）、G75 V2（3837:3033）。README 全文未出现 "G304"——罗技 G304 属 Logitech Lightspeed 一类。
  - 来源：https://github.com/krisgfx9/Wireless-Device-Battery-Monitor/blob/main/README.md#supported-devices
- **Razer / SteelSeries / Corsair / HyperX / Glorious / ROG(ASUS) / MSI / Finalmouse / Keychron / Pulsar / ATK / VXE / VGN / Redragon / AULA / DAREU / SONiX / Rapoo / ZOWIE / Royal Kludge / Machenike** 等共约 119 行。
  - 来源：https://github.com/krisgfx9/Wireless-Device-Battery-Monitor/blob/main/README.md#supported-devices
- **手柄**：PS4/PS5 DualSense（src/drivers/playstation.cpp）、PS5 PULSE Explore（054C:0ECC）、Xbox（src/drivers/xinput.cpp 走 Windows.Gaming.Input）、8BitDo（2DC8）、Switch Pro、Steam Controller。
  - 来源：https://github.com/krisgfx9/Wireless-Device-Battery-Monitor/tree/main/src/drivers
- **耳机/音箱**：Jabra、JBL、Marshall、AKG、Soundcore、Audeze、Sony WH 系列、Galaxy Buds、AirPods 等（部分通过 HeadsetControl 覆盖）。
  - 来源：https://github.com/krisgfx9/Wireless-Device-Battery-Monitor/blob/main/README.md#supported-devices
- **蓝牙通用**：任何"Windows 知道电量"的蓝牙设备（Windows 自身属性里带电量）。
  - 来源：https://github.com/krisgfx9/Wireless-Device-Battery-Monitor/blob/main/src/drivers/generic.cpp
- **手机**：Phone Link 写给开始菜单伴侣卡片的一个文件（非公开 API）。
  - 来源：https://github.com/krisgfx9/Wireless-Device-Battery-Monitor/blob/main/README.md#limitations

每个协议有独立笔记文档，例如 docs/rapoo.md、docs/eweadn.md、docs/machenike.md、docs/hyperx_haste_2.md、docs/razer_hyperspeed.md、docs/gamesir_cyclone_pro.md、docs/keychron_keyboard_firmware/README.md。
- 来源：https://github.com/krisgfx9/Wireless-Device-Battery-Monitor/tree/main/docs

---

## 3. 底层手段：拿电量到底怎么拿的

本次调查最关键的部分。**没有使用任何厂商 SDK**（唯一例外是可选外挂的 HeadsetControl），全部是直接 Win32/HID 层操作。

### 3.1 HID 层（自研薄封装）

`src/hid.h` / `src/hid.cpp` 是"共享的 Win32 HID 薄层"，注释明确说明缓冲区约定沿用 **hidapi 语义**（便于把其它项目的协议代码 1:1 移植）：
- Write/SetFeature：`data[0]` 是 report ID（设备不编号时为 0），零填充到报告长度。
- Read：前置的 0 号 report ID 被剥掉，`data[0]` 即第一个 payload 字节。

用到的 Win32 API（来自 src/hid.cpp 源码 grep）：

| API | 用途 | 出处 |
|---|---|---|
| HidD_GetHidGuid + SetupDiGetClassDevsW(..., DIGCF_PRESENT|DIGCF_DEVICEINTERFACE) + SetupDiEnumDeviceInterfaces + SetupDiGetDeviceInterfaceDetailW | 枚举所有 HID collection | https://github.com/krisgfx9/Wireless-Device-Battery-Monitor/blob/main/src/hid.cpp |
| CreateFileW(..., FILE_FLAG_OVERLAPPED)（读/写/零访问三种打开方式） | 打开 collection | 同上 |
| HidD_GetAttributes | 取 VID/PID/Version | 同上 |
| HidD_GetPreparsedData + HidP_GetCaps | 取 usage page / usage、input/output/feature 报告长度 | 同上 |
| HidP_InitializeReportForID | 为某 report ID 初始化缓冲区 | 同上 |
| WriteFile / ReadFile（OVERLAPPED + ERROR_IO_PENDING） | 收发输入/输出报告 | 同上 |
| HidD_SetFeature / HidD_GetFeature | Feature 报告（控制传输） | 同上 |
| HidD_SetOutputReport | 无中断 OUT pipe 的 collection 兜底 | 同上 |
| HidD_GetInputReport | 通过控制管道取当前 input 报告 | 同上 |
| DeviceIoControl(h, IOCTL_HID_GET_FEATURE, ...) | 取 feature 报告的另一路径 | 同上 |
| HidD_FlushQueue | 丢弃排队中的 input 报告（避免读到旧帧） | 同上 |
| HidD_GetProductString | 产品名 | 同上 |
| CM_Get_Device_Interface_PropertyW | 取 HID 物理设备的 Container Id | https://github.com/krisgfx9/Wireless-Device-Battery-Monitor/blob/main/src/drivers/generic.cpp |

### 3.2 通用回退（HID battery usage / 蓝牙 / XInput / HeadsetControl / BLE 广播）

`src/drivers/generic.cpp` 顶部注释列出几类回退，且**只在没有厂商驱动认领的设备上生效**：
1. **标准 HID 电量 usage**：`IsBatteryUsage(page, usage)` 判定为 `(page==0x06 && usage==0x20)`（Generic Device Controls / Battery Strength）或 `(page==0x85 && usage==0x65)`（Battery System page）。充电状态也用 `HidP_GetUsages(HidP_Feature/HidP_Input, 0x85, ...)` 读 1-bit / 8-bit 值。
2. **蓝牙**：走 **SetupAPI 设备属性**（不是自己实现 HFP/GATT）：`SetupDiGetDevicePropertyW` 读取蓝牙设备的电量属性（DEVPROP_TYPE_BYTE，>100 视为无效）、`DEVPKEY_Device_ContainerId`（区分同一容器的 HFP 主节点与 service 节点）、`kIsConnected`、`kClassOfDevice`（用 Class of Device 推断设备类型：Phone/Headset/Keyboard/Mouse/Gamepad），并用 `CM_Get_DevNode_Status` 过滤带 `DN_HAS_PROBLEM` 的节点。
3. **XInput / Windows.Gaming.Input**：Xbox 手柄电量走 `Windows.Gaming.Input`（WinRT `RawGameController`），见 src/drivers/xinput.cpp 头部注释（"Windows.Gaming.Input (WinRT): every Xbox controller Windows knows"）。
4. **HeadsetControl**：src/drivers/headsetcontrol.cpp 在 exe 同目录或 PATH 找 `headsetcontrol.exe`，用 `CreateProcessW` + 命名管道 `PeekNamedPipe` 读取输出（覆盖 HeadsetControl 支持的耳机）。
5. **蓝牙 LE 广播旁听**：src/drivers/ble_adverts.cpp、fastpair.cpp / fastpair_stream.h、airpods_aap.cpp / airpods_protocol.h —— 用于 AirPods/Google Fast Pair Message Stream 这类"从 LE 广播取信息"的设备（例：Marshall EMBERTON II 的电量经 Fast Pair 消息流读出，来源 https://github.com/krisgfx9/Wireless-Device-Battery-Monitor/blob/main/docs/marshall.md）。

### 3.3 厂商私有协议（举例，写清字节级细节）

README 设备表第三列即协议说明，摘录有代表性的：

| 厂商 | 协议细节 |
|---|---|
| Logitech | HID++ 1.0/2.0 feature discovery：unified battery / battery level / voltage / ADC；G435：046D:0ADF 上 CRC-16 封帧的厂商报告 + GET_BATTERY 返回 mV；G735：Centurion HID++ 厂商报告 F2，电量 feature 0x0104（百分比 + 充电中） |
| MCHOSE | 厂商 feature report（payload 取反，协议来自 alexfrih/mchose-linux）；K7 V2 Ultra+：0x4D 64 字节 report + device-info 命令 0x0900 @ FF01:0001；头戴 V9 Turbo：0x55 report + 65 01 裸命令 @ FF90:0001 / FF82:0001，回复 `55 65 <level> <state>`，state 2=放电 / 3=充电 / 4=充满 / 26=休眠；G3 V2：FF01:0010 只读查询；键盘 G75 V2：`55 05` func-config，battery 在 payload byte 32（bit7=充电） |
| Rapoo | 被动 HID status report `07` @ FF00:0002（16/19 字节，VT3 Max Gen 2 某些接收器 13 字节）；老协议 `BB` |
| EWEADN | feature report `03` @ FF00:0001：`47` 链路检查、`4F 81` 设备基础信息（电量百分比 + 充电位） |
| ASUS ROG | ROG HID battery query |
| MSI | 只读厂商查询 `0F 20` @ FF0D:00B0 与 FF00:0001，电量与充电位在一个字节 |
| Machenike | 只读 feature report `51`，状态命令 `06` |
| AJAZZ AK992 | EVision 电量查询 @ HID collection FF1C:0092 |
| Zenith / Sharkoon / DAREU EM901X 系 | Compx 协议：`08` feature report + 命令 `04`，回复 `09`（FF01:0000）或 `08 04`（FF02:0002），带 percent / charging flag / millivolts，校验和为 0x55 字节和 |
| Keychron 键盘 | 原厂固件只经蓝牙报电量；2.4G/USB 需要打了 battery patch 的固件（仓库内附 k5_max_battery.patch、q6_ultra_8k_flash.py） |
| Astro / SteelSeries / Corsair / HyperX / Glorious / Razer | 各自厂商 HID 报告或 feature report（HyperX Haste 2 为 FF00:0001 上 NGENUITY2 0x51 报告；Razer 用 feature-report 协议，BlackShark 每 5 分钟查一次） |
| XIBERIA K03S | FF90:0001 上只读 BLK 查询 |
| CROCIRIS X7 | FF0A:0001 上 WebHID 风格 AA/55 帧 0x12 device-status 查询 |

来源：https://github.com/krisgfx9/Wireless-Device-Battery-Monitor/blob/main/README.md#supported-devices
逐设备协议笔记：https://github.com/krisgfx9/Wireless-Device-Battery-Monitor/tree/main/docs

### 3.4 驱动开发的硬性规则（CONTRIBUTING.md）

上游对每个驱动规定：
- **只读**：只发送读取状态的请求，绝不改设置/灯光/模式。
- **精确匹配**：只与自己认识的 VID/PID 或独有 vendor collection 对话。
- **必须超时**：缺失设备不得让一次轮询超过约 1 秒；被动协议可以更长，但每个匹配 collection 的绝对上限 4 秒。
- **注明出处**：文件头注释里写清协议来自哪里。

来源：https://github.com/krisgfx9/Wireless-Device-Battery-Monitor/blob/main/CONTRIBUTING.md

新增设备的官方流程：`--dump` 拿到 VID/PID 与 vendor collection（usage page FFxx）-> 找协议（HeadsetControl / OpenRazer / Solaar / rivalcfg / OpenRGB / OpenLinkHub / USBPcap 抓包）-> 在 `src/drivers/<vendor>.cpp` 写 `PollXxx(PollContext&)` -> 在 `src/drivers/drivers.h` 声明并在 `src/devices.cpp` 的 `PollAllDevices()` 中调用（**必须在通用回退之前**）-> 更新 README 设备表。
- 来源：https://github.com/krisgfx9/Wireless-Device-Battery-Monitor/blob/main/CONTRIBUTING.md
- 来源：https://github.com/krisgfx9/Wireless-Device-Battery-Monitor/blob/main/src/drivers/drivers.h

---

## 4. 全部功能清单

### 4.1 显示相关（README "Display" + lang/_template.txt）
1. 任务栏文本条：图标 + 百分比；低电量（<=20%）数字变红；充电显示蓝色闪电图标，充满且仍接电变绿色对勾；休眠设备文字变暗（可关）；可选显示"已断开"设备（暗色叉号，仅当驱动明确报告无线链路断开，不从"轮询没答"推断）。
2. 同类多设备时，图标角标加最多 3 个字母的区分标签（取自设备名，如 MX / PRO），或用数字；独苗设备不加角标。
3. 主题跟随 Windows 浅/深色与 DPI；可开"任务栏文字背景"适配透明任务栏（Windhawk Taskbar Styler 之类）。
4. 多显示器：小组件显示在每块屏幕的任务栏上；"Position on the taskbar -> Show the widget on" 可选 All monitors / Main monitor only / 指定某块显示器。
5. **Battery style** 6 选 1：`Icon`、`Icon (compact, percentage)`、`Icon (compact, bar)`、`Ring`（图标外套电量环）、`Tray (device icon)`、`Tray (battery percentage)`。
6. 品牌色：15~16 个已知品牌用厂商色（罗技蓝、RAZER 绿、SteelSeries 橙、Corsair 黄、HyperX/ROG/ZOWIE 红、PlayStation、Xbox、Samsung、Apple、Jabra、JBL、Cooler Master、Steam、8BitDo 紫粉），深浅任务栏各一套；规则在 src/brands.cpp。
   - 来源：https://github.com/krisgfx9/Wireless-Device-Battery-Monitor/blob/main/src/brands.cpp
7. 任务栏纵向排列时左右任务栏变列布局；小组件可沿任务栏拖动并记住位置；"Position on the taskbar" 设置与通知区的距离（支持自定义像素值）。
8. 托盘模式：每设备一个图标（画数字或画图标+电量条），20% 时弹 "Low battery" 通知；任务栏纵向或找不到任务栏时自动切到托盘模式。
9. 20 种界面语言（lang/*.txt 纯 UTF-8 文本，左英右译）：ar/de/es/fa/fr/he/hu/it-IT/ja/ko/pl/pt-BR/ru/sv/th/tr/uk/vi/zh-CN/zh-TW + 模板。
   - 来源：https://github.com/krisgfx9/Wireless-Device-Battery-Monitor/tree/main/lang

### 4.2 菜单项（README "Display" 末尾 + lang/_template.txt）
- 每个设备子菜单：显示/隐藏该设备、Rename device...（<=64 字符，存 `HKCU\Software\WirelessBattery\DeviceAliases`）、Reset to original name、Battery alerts（Use default / Disable / 5% 到 40% 逐档）、Battery history...、View in dashboard...
- 主菜单：显示模式、显示设置、Refresh now、Start with Windows、Request support for a device...、Clear all battery history、Check battery every {seconds}、Default battery alert、Use this level for all devices、Language、Brand colors、Show percent sign、Mark devices on a 2.4 GHz receiver、Hide last known/asleep devices、Keep last known battery for mice、Move to tray when no devices、Show disconnected devices、Dim sleeping devices、Record battery history、Animate charging devices、Show on MyDockFinder、Support the project...、Exit。
- 完整短语表：https://github.com/krisgfx9/Wireless-Device-Battery-Monitor/blob/main/lang/_template.txt

### 4.3 智能电量提醒（Smart Battery Alerts，实验性）
- **每设备独立阈值**：Use default / Disable notifications / 5%、10%、15%、20%、25%、30%、35%、40%；默认 20%。存 `HKCU\Software\WirelessBattery\AlertThresholds`（按 device key）；主菜单 "Default battery alert" 改全局默认（Off 或 5-40%），"Use this level for all devices" 清除逐设备设置（存 `DefaultAlertThreshold`）。
- 通知文案类型："{name} is at {percent}%"、"{name} may run out in {time}"（Warn when a battery won't last the day）、"Notify when charged to {percent}% (saves the battery)"、"Battery almost empty"、"Battery critically low"、"Fully charged"、"{name} is fully charged."、"Warn again at 10% and 5%"。
  - 来源：https://github.com/krisgfx9/Wireless-Device-Battery-Monitor/blob/main/README.md#smart-battery-alerts-experimental
  - 来源：https://github.com/krisgfx9/Wireless-Device-Battery-Monitor/blob/main/lang/_template.txt

### 4.4 电量历史与洞察（Battery history & insights）
- 原生、DPI 感知的历史查看器，跟随 Windows 主题；24 小时 / 7 天 / 30 天三个窗口，画已连接设备的采样曲线；给出最新值、最低/最高、百分点变化、采样数。
- 记录规则：**仅本地**、仅对"已连接且清醒且上报数值百分比"的设备；每设备最多每 30 分钟采一次（充电状态切换最少间隔 60 秒）；保存至多 30 天；本地文件 <2 MB。
- 耗尽预估：需要 >=4 个点、>=2 小时、>=3 个百分点下降、较新读数、稳定的放电段；充电中/旧数据/数据不足时不给预估；设备自报 runtime 不可用；是近似值不是保证。
- 文件位置：`%LOCALAPPDATA%\WirelessBattery\battery_history.tsv`（设备身份为编码、非加密）。
- 可清空单设备历史 / "Clear all battery history"。
  - 来源：https://github.com/krisgfx9/Wireless-Device-Battery-Monitor/blob/main/README.md#battery-history--insights

### 4.5 设备仪表盘（Device dashboard）
- "Device dashboard..." / "View in dashboard..." 打开一个窗口：总览（每设备电量与耗电率）、详情页（耗电率、满电续航、硬件上报设计容量时的电池健康、左右耳塞与充电仓各自电量、7 天趋势、近期充电会话）、耗电率并排对比、充电会话历史。
  - 来源：https://github.com/krisgfx9/Wireless-Device-Battery-Monitor/blob/main/README.md#battery-history--insights
- 相关源码：src/dashboard.cpp、src/battery_history.cpp、src/battery_intelligence.cpp、src/charge_estimate.h、src/runtime_estimate.h。
  - 来源：https://github.com/krisgfx9/Wireless-Device-Battery-Monitor/tree/main/src

### 4.6 其它
- **"Request support for a device..."**：UI 里选设备 -> 生成公开列表（krisgfx.com/tools）-> 开/更新 GitHub issue；"Copy full report" 把完整 `--dump` 放剪贴板；数据仅在点 Send 时发送。
- **Windows 自动更新**：stable 通道启动后 30 秒、之后每 24 小时检查一次；下载 `SHA256SUMS.txt` + 签名，用内置公钥验签，再核对 SHA-256 才运行安装器；只经 WinHTTP/BCrypt 访问 GitHub 公共 API，不带设备信息；dev/test 通道禁用。
  - 来源：https://github.com/krisgfx9/Wireless-Device-Battery-Monitor/blob/main/README.md#updates-on-windows
  - 来源：https://github.com/krisgfx9/Wireless-Device-Battery-Monitor/tree/main/src （update_core.cpp、update_signature.cpp、update_win.cpp）
- **忽略设备**：注册表字符串 `HKCU\Software\WirelessBattery\IgnoreDevices` 写 VID:PID 列表（逗号分隔），应用永不再打开该设备；绘图板自动跳过。
- **可移植 ZIP / Inno Setup 安装器**（per-user 免管理员；all-users 需管理员；未代码签名会有 SmartScreen 提示）。
  - 来源：https://github.com/krisgfx9/Wireless-Device-Battery-Monitor/blob/main/README.md#install
- **YASB 状态栏集成**：仓库自带 `docs/wireless-battery-yasb.ps1`（约 19.8 KB）把 `--json`/`status.json` 接到 YASB widget；`docs/yasb.md` 是配置说明。
  - 来源：https://github.com/krisgfx9/Wireless-Device-Battery-Monitor/blob/main/docs/wireless-battery-yasb.ps1
  - 来源：https://github.com/krisgfx9/Wireless-Device-Battery-Monitor/blob/main/docs/yasb.md

---

## 5. 依赖 / 许可 / 语言 / 构建 / 规模

### 5.1 依赖
- 代码风格要求："C++17, Win32 only, **no third-party dependencies**"。
  - 来源：https://github.com/krisgfx9/Wireless-Device-Battery-Monitor/blob/main/CONTRIBUTING.md
- 唯一外部二进制：**HeadsetControl**（GPL，因其许可要求在 release 中一并附带源码 tarball）。
  - 来源：https://github.com/krisgfx9/Wireless-Device-Battery-Monitor/releases
  - 来源：https://github.com/krisgfx9/Wireless-Device-Battery-Monitor/blob/main/installer/THIRD_PARTY_NOTICES.txt
- Windows 链接库（src/windows/CMakeLists.txt）：hid setupapi cfgmgr32 ole32 oleaut32 comctl32 gdi32 runtimeobject ws2_32 winhttp bcrypt version bluetoothapis d3d11 dxgi d2d1 dcomp dwmapi；静态链接（-static），输出 `BatteryHub.exe`。
  - 来源：https://github.com/krisgfx9/Wireless-Device-Battery-Monitor/blob/main/src/windows/CMakeLists.txt
- 协议出处（README "Credits"）引用了大量其它开源项目：HeadsetControl、OpenRazer、Solaar、HaloBattery、SDL 的 8BitDo/Flydigi HID 驱动、2.4G-battery-viewer、MouseDock/BrimDeck、jbl-quantum-linux、QuantumEngine 等。
  - 来源：https://github.com/krisgfx9/Wireless-Device-Battery-Monitor/blob/main/README.md#credits

### 5.2 许可
- **GNU General Public License v3.0 or later**。来源：https://github.com/krisgfx9/Wireless-Device-Battery-Monitor/blob/main/LICENSE
- README 原文："You may use, modify and redistribute this software, but anything you distribute that is based on it must be released under the same license, with its source code."
  - 来源：https://github.com/krisgfx9/Wireless-Device-Battery-Monitor/blob/main/README.md#license

### 5.3 语言与构建
- 主体：C++（仓库语言统计：C++ 2,361,251 字节；Inno Setup 28,473；PowerShell 16,375；Makefile 14,503；Python 14,318；Shell 12,281；CMake 10,514；C 5,857；Batchfile 3,672）。
  - 来源：https://api.github.com/repos/krisgfx9/Wireless-Device-Battery-Monitor/languages
- Windows 构建：MinGW-w64（MSYS2）+ `make`（开发构建版本 0.0.0）、`build.bat`（纯 cmd + g++/windres）、`build-msvc.bat`（VS2019+）；也可 CMake（3.16+，C++17）构建 Linux 端口；Windows 端也有 CMake 选项 `-DWB_BUILD_WINDOWS=ON`。
  - 来源：https://github.com/krisgfx9/Wireless-Device-Battery-Monitor/blob/main/README.md#build
  - 来源：https://github.com/krisgfx9/Wireless-Device-Battery-Monitor/blob/main/CMakeLists.txt
- Linux 构建：GTK4 + Cairo + hidraw，需 udev 规则。
  - 来源：https://github.com/krisgfx9/Wireless-Device-Battery-Monitor/blob/main/README.md#linux-experimental
- CI：.github/workflows/build.yml（Windows）、cmake-linux.yml（Linux）、pr-safety.yml（PR 安全检查）。
  - 来源：https://github.com/krisgfx9/Wireless-Device-Battery-Monitor/tree/main/.github/workflows

### 5.4 规模（由 git tree API 统计，2026-12-09）

| 指标 | 数值 |
|---|---|
| 仓库全部 blob | 430 个 / 3,183,056 字节 |
| src/ | 216 文件 / 1,729,480 字节 |
| src/drivers/ | **158 文件 / 1,073,420 字节** |
| tests/ | 112 文件 |
| .cpp 文件 | 259 |
| .h 文件 | 65 |
| lang/ | 20 个语言文件 + 模板 |
| docs/ | 约 45 个协议笔记/工具文档 |

- 来源：https://api.github.com/repos/krisgfx9/Wireless-Device-Battery-Monitor/git/trees/HEAD?recursive=1
- 最大的几个源文件：src/main.cpp 139,710 B、src/widget.cpp 130,083 B、src/drivers/aula.cpp 27,378 B、src/drivers/airpods_aap.cpp 25,772 B、src/drivers/keychron.cpp 25,231 B。

---

## 6. 已知限制与未支持设备

README "Limitations" 一节列举的（要点）：
1. **罗技 046D:C542**（C-U0019 Wireless Receiver，M280/M185/M190/M220 附带）：不讲 HID++，只有一个标准鼠标 collection 和一个厂商 feature report（ID 5，7 字节），读不到电量；Solaar 同样不支持。
2. **KM901 无线键鼠套装**（00DA:8510）：唯一 vendor feature report（ID 5，8 字节，usage page FF00）开关机读数相同，不带电量。
3. **HECATE G2 Wireless 7.1**（35BB:A009 / A209）：dongle 无已知电量查询。
4. **Keychron 键盘**：原厂固件只走蓝牙报电量；2.4G/USB 需要打 battery patch 的固件，且 Keychron Launcher 更新会抹掉补丁。
5. **Weltrend / XiiSound USB 音频接收器**（040B:0897，Havit Fuxi-H3/H7、Redragon H510-PRO/H848/H878、SIGNO WP-601 等）：只有固件升级和 DRM 校验通道，无电量查询（HAVIT 已确认 dongle 根本不把电量传给 PC）。
6. **Hator Rockfall 3 TKL**（379A:0300）：无已知电量查询。
7. **Victrix Pro BFG Reloaded (PC)**（0E6F:0258）：在 Windows 里表现为有线 Xbox 360 手柄，XInput 无电量。
8. **BigBigWon Armor X Pro**：在 dongle 上假装成"永远是满"的有线 Xbox 手柄，真实电量只能走蓝牙侧；且与 Xbox Series 手柄共用 USB ID 045E:0B12，可能导致真手柄被隐藏。
9. **Baseus AeQur GH02 / A4Tech Bloody MR710 等 Actions 2.4G dongle**（10D6:4802 / 4801）：只有音频、媒体键和固件升级通道。
10. **Weikav Lucky65 v1**（0603:0351）：固件不通过 2.4G dongle 报电量。
11. **Rapoo**：只支持 Nordic 54L 的 07 报告与老 BB（VT3 Pro / VT1 Pro Max / VT9 Pro 接收器）；CH584 的 08、办公 MT/M 系列不覆盖；一次刷新最多等 4 秒。
12. **Solakaka SM809 Pro**：鼠标约每 5 秒推一次状态，首次刷新可能需 5 秒；插线时读数偏高约 10%；关机后接收器会一直重复旧值（不显示）。
13. **GameSir Cyclone Pro**：dongle 不带电量，电量来自手柄的蓝牙 LE；需先在 Windows 配对；每 2 分钟刷新；充电时无百分比；未配对时显示为 Xbox 手柄 "Full"。
14. **RAWM**：只测过 Leviathan V4（1915:2346）；其它型号、RAWM HS 键盘不覆盖；鼠标休眠时一次刷新约多耗 1 秒。
15. **Flydigi**：只针对 Vader 5 Pro 与 Apex 5；蓝牙和其它型号不覆盖；百分比是粗粒度。
16. **未覆盖清单**：表外的 MSI 设备、Razer Kraken 耳机、表外的 Barracuda 变体、除 Haste 2 系列外的 HyperX Pulsefire 鼠标、Xbox 无线耳机（走 Xbox adapter）均不支持。
17. **其它**：部分 2.4G 设备用未公开协议，尚不支持。
18. **休眠设备**可能不响应；保留上次值并变暗（Logitech 接收器会把休眠设备踢出链路，保留 30 分钟）。
19. **拥挤的任务栏**：Windows 11 居中任务栏按钮可能压到小组件。
20. **Phone Link** 手机电量读的是"开始菜单伴侣卡片"的文件，非公开 API，可能随 Phone Link 更新而变。
- 来源：https://github.com/krisgfx9/Wireless-Device-Battery-Monitor/blob/main/README.md#limitations

---

## 7. TrafficMonitor 插件的结构要求（官方 wiki + 主仓库源码）

### 7.1 官方 wiki《插件开发指南》要点
来源：https://github.com/zhongyang219/TrafficMonitor/wiki/插件开发指南 （页面标注最后编辑 2022-11-20）

- 从 TrafficMonitor **1.82** 起支持插件系统；插件用于在任务栏和主窗口显示自定义项目。
- 插件必须写成 **C++ 动态库（DLL）**；把 `include/PluginInterface.h` 加进项目。
  - https://github.com/zhongyang219/TrafficMonitor/blob/master/include/PluginInterface.h
- **必须导出一个 C 风格函数**：
  ```cpp
  extern "C" __declspec(dllexport) ITMPlugin* TMPluginGetInstance();
  ```
  返回一个**已存在的单例对象**指针；框架不负责释放它。
- 写一个类继承 `ITMPlugin`（实现纯虚函数）；每个显示项目写一个类继承 `IPluginItem`（实现纯虚函数），一般作为 `ITMPlugin` 派生类的成员变量。
- 编译出的 DLL 复制到 TrafficMonitor 主程序目录下的 `plugins` 目录，启动即自动加载；在"其他功能 -> 插件管理"里可见。
- MFC 模板：https://github.com/zhongyang219/TrafficMonitorPlugins/tree/main/PluginTemplate （非 MFC/Qt/Win32 不用）。
- 官方示例：`PluginDemo`（时间、日期 + 自绘示例）。
  - https://github.com/zhongyang219/TrafficMonitor/tree/master/PluginDemo
- 调试工具：`PluginTester`（TrafficMonitorPlugins 仓库），把插件与 PluginTester 放同一解决方案、产物同目录即可加载调试。
  - https://github.com/zhongyang219/TrafficMonitorPlugins/tree/main/PluginTester
- 接口说明（wiki 原文要点）：
  - `GetAPIVersion()`：插件开发者**不应修改也不应重写**。
  - `GetItem(int index)`：按 index 返回 `IPluginItem*`；**必须判断 index 范围**，越界返回空指针。
  - `DataRequired()`：**主程序每隔一定时间调用一次**，插件在这里获取一次所有显示项目的数据。
  - `ShowOptionsDialog(void* hParent)`：可选；若重写则**必须**返回 `OR_OPTION_CHANGED` 或 `OR_OPTION_UNCHANGED`（不能返回 `OR_OPTION_NOT_PROVIDED`）。
  - `GetInfo(PluginInfoIndex)`：返回 TMI_NAME / TMI_DESCRIPTION / TMI_AUTHOR / TMI_COPYRIGHT / TMI_VERSION / TMI_URL；**勿返回空指针**。
  - `OnMonitorInfo(const MonitorInfo&)`：可选，主程序把网速/CPU/内存/温度等传给插件。
  - `GetTooltipInfo()`：可选，鼠标提示文本；**勿返回空指针**（返回空串则不显示）。
  - `OnExtenedInfo(ExtendedInfoIndex index, const wchar_t* data)`：可选，主程序回传信息（如 `EI_CONFIG_DIR` 配置目录）。
  - `IPluginItem`：`GetItemName()`（显示项目名，勿空指针）、`GetItemId()`（**唯一 ID，只含字母和数字**，勿与其他插件重复）、`GetItemLableText()`、`GetItemValueText()`、`GetItemValueSampleText()`（示例文本，也用于计算宽度）。
  - `IsCustomDraw()`：true 则主程序调用你的 `DrawItem(void* hDC, int x, int y, int w, int h, bool dark_mode)` 自绘，此时三个文本 getter 的返回值被忽略；false 则主程序用文本绘制。
  - `GetItemWidth()`：返回 **96 DPI 下的宽度**，主程序按当前 DPI 缩放；是"所需最小宽度"，`DrawItem` 的 w 可能更大。
  - `GetItemWidthEx(void* hDC)`：兼容旧版新增；主程序先调它，**返回 0 才回退**到 `GetItemWidth()`。
  - `OnMouseEvent(MouseEventType type, int x, int y, void* hWnd, int flag)`：MT_LCLICKED / MT_RCLICKED / MT_DBCLICKED；flag 含 MF_TASKBAR_WND；**返回 1 表示插件已完全处理该事件**（例如 MT_RCLICKED 返回 0 会弹出主程序右键菜单）。

### 7.2 接口头文件（include/PluginInterface.h）关键定义

来源：https://github.com/zhongyang219/TrafficMonitor/blob/master/include/PluginInterface.h

- `ITMPlugin::GetAPIVersion()` 默认返回 **8**；API 版本历史：1 初始、2 加 GetTooltipInfo、3 加 GetItemWidthEx/OnMouseEvent、4 加 OnKeboardEvent/OnItemInfo、5 加 GetCommandName/GetCommandIcon/OnPluginCommand、6 加 GetResourceUsageGraphType/GetResourceUsageGraphValue、7 加 OnInitialize、8 加 DrawItemEx/IsDoubleLineExclusive。
- `IPluginItem` 必实现纯虚：GetItemName、GetItemId、GetItemLableText、GetItemValueText、GetItemValueSampleText；可选：IsCustomDraw、GetItemWidth、DrawItem、GetItemWidthEx、OnMouseEvent、OnKeboardEvent、OnItemInfo、IsDrawResourceUsageGraph、GetResourceUsageGraphValue、DrawItemEx(IPluginDrawer*, ...)、IsDoubleLineExclusive。
- `ITMPlugin` 必实现纯虚：GetItem、DataRequired、GetInfo；可选：ShowOptionsDialog、OnMonitorInfo、GetTooltipInfo、OnExtenedInfo、GetPluginIcon、GetCommandCount/GetCommandName/GetCommandIcon/OnPluginCommand/IsCommandChecked、OnInitialize(ITrafficMonitor*)。
- `ExtendedInfoIndex` 含：EI_LABEL_TEXT_COLOR、EI_VALUE_TEXT_COLOR、EI_DRAW_TASKBAR_WND、EI_CONFIG_DIR（配置文件目录），以及任务栏/主窗口各类显示模式开关。
- `ITrafficMonitor`（宿主句柄）：GetMonitorValue、GetMonitorValueString、ShowNotifyMessage(const wchar_t*)（弹通知）、GetLanguageId、GetPluginConfigDir、GetDPI、GetThemeColor、GetStringRes、GetMainWindowHwnd、GetTaskbarWindowHwnd。
- `IPluginDrawer`（API 8 新增的绘制抽象）：DrawWindowText、SetDrawRect、FillRect、DrawRectOutLine、DrawBitmap、DrawIcon、GetTextExtent、DrawLine、GetHDC。
- 文件末尾注释明确："插件 dll 需导出以下函数：ITMPlugin* TMPluginGetInstance();，返回一个 ITMPlugin 接口对象指针；此对象通常应为全局或静态对象，程序运行结束前不应被释放。"

### 7.3 宿主加载与调用（TrafficMonitor/PluginManager.cpp、TrafficMonitorDlg.cpp）

来源：https://github.com/zhongyang219/TrafficMonitor/blob/master/TrafficMonitor/PluginManager.cpp
- 插件目录 = 主程序目录下的 `plugins` 子目录，枚举 `*.dll`。
- `LoadLibrary` 加载 -> `GetProcAddress(module, "TMPluginGetInstance")` 取导出函数（取不到则标 PS_FUNCTION_GET_FAILED）-> 调用得到 `ITMPlugin*`。
- 检查 `plugin->GetAPIVersion()` 与宿主支持的版本（不匹配则 PS_VERSION_NOT_SUPPORT）。
- 调 `plugin->OnInitialize(&theApp)`。
- 建目录 `<config>\plugins\`，然后 `plugin->OnExtenedInfo(ITMPlugin::EI_CONFIG_DIR, config_dir.c_str())` 把插件配置目录告诉插件。
- 逐个调 `GetInfo(index)` 存进 PluginInfo，再调 `GetItem(index)` 收集所有 `IPluginItem`，建立 item -> plugin 的映射。

来源：https://github.com/zhongyang219/TrafficMonitor/blob/master/TrafficMonitor/TrafficMonitorDlg.cpp
- **`DataRequired()` 在主窗口 UI 线程上被调用**（在 TrafficMonitorDlg.cpp 的定时器处理里遍历 `theApp.m_plugins.GetPlugins()`，先 `plugin->DataRequired()`，紧接着构造 `ITMPlugin::MonitorInfo` 并调 `OnMonitorInfo`）。
- 相关定时器：`MAIN_TIMER` 1000 ms、`TASKBAR_TIMER` 100 ms、`MONITOR_TIMER` = 用户设置的 `monitor_time_span`（另有一个 `MonitorThreadCallback` 线程负责真正的监控数据采集）。也就是说：**DataRequired 的调用频率约 1 秒一次**，并且**运行在 UI 线程**上。

### 7.4 因此，一个 TrafficMonitor 插件在结构上"必须"具备

1. 一个 **x64 DLL**（插件目录为 `plugins`，需与宿主位数一致），导出 `TMPluginGetInstance`。
2. 引用官方 `include/PluginInterface.h`，实现 `ITMPlugin`（GetItem / DataRequired / GetInfo 必实现）与至少一个 `IPluginItem`（5 个纯虚必实现）。
3. 每个显示项目要有**全局唯一的 `GetItemId()`**（只能字母数字），否则在"显示项目"菜单里会与其他插件冲突。
4. 若要自绘：`IsCustomDraw()=true` + 实现 `DrawItem(HDC, ...)`（必要时实现 `GetItemWidthEx(HDC)`，返回 0 才回退 `GetItemWidth()`；宽度按 96 DPI 给），或用 API 8 的 `DrawItemEx(IPluginDrawer*, ...)`。
5. 若要有设置项：实现 `ShowOptionsDialog(void* hParent)` 并返回 `OR_OPTION_CHANGED` / `OR_OPTION_UNCHANGED`。
6. 若要发通知：用 `OnInitialize(ITrafficMonitor*)` 存下宿主指针，再 `app->ShowNotifyMessage(...)`。
7. 配置目录：从 `OnExtenedInfo(EI_CONFIG_DIR, ...)` 取，或 `app->GetPluginConfigDir()`。
8. **线程模型（关键）**：`DataRequired()` 由宿主在 **UI 线程**、约每秒一次地调用；官方 wiki 明确要求"不要在 GetItemValueText() 里取数据，而在 DataRequired() 里取"。由于 `DataRequired()` 在 UI 线程执行且随后立刻用于绘制，**任何 USB/HID I/O 都不应直接放在 DataRequired() 里阻塞**，否则会卡住 TrafficMonitor 界面。
9. 可选：`GetTooltipInfo()`（悬浮提示）、`OnMouseEvent()`（如双击刷新、右键拦截）、`GetCommandCount`/`OnPluginCommand`（插件菜单项）、`GetPluginIcon()`。

---

## 8. 同类项目现状

### 8.1 hiipolf/TrafficMonitor-WDBattery-Monitor-Plugin
- 来源：https://github.com/hiipolf/TrafficMonitor-WDBattery-Monitor-Plugin
- **它是 krisgfx9/Wireless-Device-Battery-Monitor 的 fork**（API 返回 "fork": true，parent 即上游），创建于 2026-12-09T01:03:30Z，只有 main 一个分支。
- 与上游 **内容完全一致**：`gh api repos/hiipolf/.../compare/HEAD...krisgfx9:main` 返回 `{"status":"identical","ahead":0,"behind":0,"files":0}`。
- 文件树与上游一致：src/、src/drivers/、lang/、docs/、installer/、tests/、native/、linux/、cmake/、scripts/、res/、Makefile、CMakeLists.txt、README.md（98849 字节，与上游同）、LICENSE（GPL-3.0，35149 字节）。
- **没有**任何 TrafficMonitor 插件骨架：没有 PluginInterface.h、没有 ITMPlugin 实现、没有 plugins/ 目录、没有 .vcxproj；它是上游原样的镜像（连 README 第一行都还是 "# BatteryHub"）。
  - 来源：https://api.github.com/repos/hiipolf/TrafficMonitor-WDBattery-Monitor-Plugin/git/trees/HEAD?recursive=1
- 结论（事实）：该仓库当前**只完成了"fork 一份上游"这一步**，尚未开始插件化改造。

### 8.2 Heisenberg1159/TrafficMonitor-2.4G-Wireless-Battery（先例）
- 来源：https://github.com/Heisenberg1159/TrafficMonitor-2.4G-Wireless-Battery
- 许可 **MIT**（src/PluginInterface.h 属 TrafficMonitor，按其自身许可分发，见 THIRD_PARTY_NOTICES.md）；C++；**2026-11-11 建仓**，1 个 open issue，1 fork。
- 文件结构（已是一个真正的 TrafficMonitor 插件）：
  - `src/PluginInterface.h`（**内嵌了一份 TrafficMonitor 接口头**，API 版本 8）
  - `src/plugin.cpp`（ITMPlugin 实现）、`src/battery_monitor.{h,cpp}`（后台轮询线程）、`src/battery_render.{h,cpp}`、`src/gdiplus_drawer.{h,cpp}`、`src/hid_device.{h,cpp}`（自研 Win32 HID 封装）、`src/options_dialog.{h,cpp}`、`src/cli.cpp`（WirelessBatteryCli.exe）、`src/host_test.cpp`（PluginHostTest.exe，像 TrafficMonitor 一样加载 DLL）、`src/render_preview.cpp`（RenderPreview.exe）、`src/protocols/*`（compx_mouse.cpp、logitech_mouse.cpp、mchose_keyboard.cpp、provider_base.*、registry.cpp）
  - `docs/ADDING_A_DEVICE.md`（11.9 KB 分步指南）、`docs/AI_PROMPT.md`
- **已支持设备**：VGN DragonFly F1 SE（3554:FB50，compx-mouse）、**罗技 G304 LIGHTSPEED（046D:C53F，logitech-lightspeed-mouse，HID++ 2.0 长报文）**、MCHOSE K99 V3（3837:3033，mchose-glw-keyboard）、Pulsar X2 V2 Mini（3554:F508，未实测）、其它 Compx 接收器。
  - 来源：https://github.com/Heisenberg1159/TrafficMonitor-2.4G-Wireless-Battery/blob/main/README.md
- **做法与坑**（README/源码原话要点）：
  - **不额外消耗设备电量**：只问接收器自己缓存的数值，不唤醒鼠标/键盘的无线电。
  - **绝不阻塞 TrafficMonitor**：所有 USB I/O 跑在**一条低优先级后台线程**上，带硬超时（协议单次 <=300 ms）。
  - **只读**：只发送读命令。
  - 罗技 Lightspeed 是例外：HID++ 电量由鼠标自己应答（醒时经无线电，约 10-30 ms/请求）；休眠时接收器直接忽略/拒绝，不会唤醒设备。G304 用 AA 电池，百分比直接取 `0x1000` 上报值，**不做电压曲线估算**，且**不上报电压与充电状态**。
  - 架构：`TrafficMonitor UI 线程 -- DataRequired() --> 复制最新快照（绝不阻塞）`；后台线程每 N 秒轮询一次，尝试所有已注册协议，等回复 <=300 ms。
  - 接口实现细节：`IPluginItem::DrawItem(HDC)` 是 TrafficMonitor <=V1.86 唯一的自绘钩子（DrawItemEx / IPluginDrawer 是后来才有的，新宿主仍先调 DrawItem），所以在 DrawItem 里画可兼容所有版本且不会画两次；`GetItemWidthEx(hDC)` 用 `GetTextExtentPoint32W` 算宽；双击（MT_DBCLICKED）触发 `RequestRefresh()`。
  - 宿主交互：用 `OnExtenedInfo(EI_CONFIG_DIR)` 拿配置目录、`EI_DRAW_TASKBAR_WND` / `EI_VALUE_TEXT_COLOR` / `EI_LABEL_TEXT_COLOR` 拿画笔颜色；`OnInitialize` 拿 `ITrafficMonitor*` 以便 `ShowNotifyMessage` 弹低电量通知。
  - 配置：`WirelessBattery.ini`（display_style、poll_interval_sec、low_battery_warn、charging_mark、sleep_mark、debug_log），右键菜单可打开并"立即刷新"。
  - 构建：VS2022 + 自带 CMake/Ninja，`build.bat` 产出 `WirelessBattery.dll` / `WirelessBatteryCli.exe` / `PluginHostTest.exe` / `RenderPreview.exe`；静态 CRT（MultiThreaded$<CONFIG:Debug>:Debug），直接丢进 plugins 无需装运行时。
  - 插件系统：设备协议层与插件解耦 -- 新增一种接收器 = 一个 provider 文件 + `src/protocols/registry.cpp` 加一行。
  - 协议来源致谢：andrewrabert/python-pulsar-mouse-tool（Compx）、HHHHHH233333/2.4G-battery-viewer（罗技/ROG/雷柏/迈从 M HUB）、kmizmal/mchose-battery、Tensyd/mchose-battery。
  - 明确的"坑"：`docs/ADDING_A_DEVICE.md` 里有 "Safety rules" 一节；`docs/AI_PROMPT.md` 提示新增设备必须先确认"设备休眠时回复必须在几 ms 内来自接收器缓存"（即不唤醒设备）。
  - 已存在的 open issue #2：「无读数 3 秒快重试、配置模板排版与描述补充（依赖 G304 设备 PR）」。
- 与上游的关系：**该插件与上游是两套独立实现**（README 明确"未包含这些项目的代码。本插件是独立的 C++ 实现"），但其协议来源与上游有重叠（Compx、Logitech HID++、迈从 M HUB）。

---

## 9. 本仓库（TrafficMonitorPlugins）现状备注

- 本仓库已有 `Plugins/Battery/`（一个 MFC 风格的 `CBattery : ITMPlugin` + `CBatteryItem`，含 OptionsDlg、DataManager、GdiPlusTool），与本次调查无关，仅记录其存在。
  - 来源：`D:\AI-Data\杂活\TrafficMonitorPlugins\Plugins\Battery\Battery.h`
- 本仓库**没有** `docs/research/` 目录，本文件为新建。
- 本仓库根 README 指明插件开发应参考官方 wiki，并说明插件需放进 TrafficMonitor 的 `plugins` 目录、在"插件管理"中可见、并在 `plugins_version.xml` 登记版本号。
  - 来源：`D:\AI-Data\杂活\TrafficMonitorPlugins\README.md`

---

## 10. 未查到 / 存疑的事项

1. **TrafficMonitor wiki《插件开发指南》页面本身无法用 raw 方式直接抓取**（raw.githubusercontent.com/wiki/... 与 curl 均返回空/被截断），本文 wiki 内容是通过浏览器渲染 `https://github.com/zhongyang219/TrafficMonitor/wiki/插件开发指南` 得到的正文；wiki 页标注最后编辑日期为 **2022-11-20**，因此**没有覆盖 API 8（DrawItemEx / IPluginDrawer）与 OnInitialize**，这部分以主仓库 include/PluginInterface.h 为准。
2. **TrafficMonitor 主程序与插件的官方支持矩阵**（哪些 TrafficMonitor 版本支持哪个 API 版本）没有在 wiki 中明确给出，只在 PluginInterface.h 的版本历史注释里体现；官方插件下载页 download/plugin_download.md 未在本次调查中读取。
3. **上游 BatteryHub 的精确"行数"未取得**：GitHub API 不提供行数统计，本文用的是字节数与文件数（可用 cloc 在本地 clone 后统计，但本机 git clone 因证书问题失败，见下）。
4. **本机 `git clone https://github.com/...` 失败**（`schannel: AcquireCredentialsHandle failed: SEC_E_NO_CREDENTIALS`），所以所有上游内容都是通过 `gh api`（已登录账号 hiipolf）逐文件读取的，**未做本地编译验证**。
5. **上游各厂商驱动的实际硬件验证覆盖率无法量化**：README 用 "tested / untested" 逐格标注，未汇总成比例；本调查未逐行核对 119 行表格的所有 tested 标注。
6. **Heisenberg 插件的 docs/ADDING_A_DEVICE.md "Safety rules" 与第 3 节"确认不唤醒设备"全文未逐字读取**，只读到标题与被 grep 命中的行。
7. **上游 20 个语言文件的实际翻译完整度未核**（只读了 lang/zh-CN.txt 开头若干行与 lang/_template.txt 全量短语表）。
8. **TrafficMonitor 的 plugins_version.xml 与插件下载页的登记要求**只从本仓库 README 读到描述，未读取实际 XML 格式。
9. **上游 macOS 端口**（PR #4262）只在 issue 摘要层面见到，未验证代码可用性。

---

## 附：引用到的 URL 清单

上游：
- https://github.com/krisgfx9/Wireless-Device-Battery-Monitor
- https://github.com/krisgfx9/Wireless-Device-Battery-Monitor/blob/main/README.md
- https://github.com/krisgfx9/Wireless-Device-Battery-Monitor/blob/main/LICENSE
- https://github.com/krisgfx9/Wireless-Device-Battery-Monitor/blob/main/CONTRIBUTING.md
- https://github.com/krisgfx9/Wireless-Device-Battery-Monitor/blob/main/CMakeLists.txt
- https://github.com/krisgfx9/Wireless-Device-Battery-Monitor/blob/main/Makefile
- https://github.com/krisgfx9/Wireless-Device-Battery-Monitor/blob/main/src/hid.h
- https://github.com/krisgfx9/Wireless-Device-Battery-Monitor/blob/main/src/hid.cpp
- https://github.com/krisgfx9/Wireless-Device-Battery-Monitor/blob/main/src/hid_listener.cpp
- https://github.com/krisgfx9/Wireless-Device-Battery-Monitor/blob/main/src/devices.h
- https://github.com/krisgfx9/Wireless-Device-Battery-Monitor/blob/main/src/devices.cpp
- https://github.com/krisgfx9/Wireless-Device-Battery-Monitor/blob/main/src/drivers/drivers.h
- https://github.com/krisgfx9/Wireless-Device-Battery-Monitor/blob/main/src/drivers/generic.cpp
- https://github.com/krisgfx9/Wireless-Device-Battery-Monitor/blob/main/src/drivers/xinput.cpp
- https://github.com/krisgfx9/Wireless-Device-Battery-Monitor/blob/main/src/drivers/headsetcontrol.cpp
- https://github.com/krisgfx9/Wireless-Device-Battery-Monitor/blob/main/src/drivers/ble_adverts.cpp
- https://github.com/krisgfx9/Wireless-Device-Battery-Monitor/blob/main/src/drivers/logitech.cpp
- https://github.com/krisgfx9/Wireless-Device-Battery-Monitor/blob/main/src/drivers/mchose.cpp
- https://github.com/krisgfx9/Wireless-Device-Battery-Monitor/blob/main/src/refresh_policy.h
- https://github.com/krisgfx9/Wireless-Device-Battery-Monitor/blob/main/src/widget.cpp
- https://github.com/krisgfx9/Wireless-Device-Battery-Monitor/blob/main/src/brands.cpp
- https://github.com/krisgfx9/Wireless-Device-Battery-Monitor/blob/main/src/status_json.cpp
- https://github.com/krisgfx9/Wireless-Device-Battery-Monitor/blob/main/src/windows/CMakeLists.txt
- https://github.com/krisgfx9/Wireless-Device-Battery-Monitor/blob/main/src/drivers/CMakeLists.txt
- https://github.com/krisgfx9/Wireless-Device-Battery-Monitor/blob/main/lang/_template.txt
- https://github.com/krisgfx9/Wireless-Device-Battery-Monitor/blob/main/lang/zh-CN.txt
- https://github.com/krisgfx9/Wireless-Device-Battery-Monitor/tree/main/src/drivers
- https://github.com/krisgfx9/Wireless-Device-Battery-Monitor/tree/main/docs
- https://github.com/krisgfx9/Wireless-Device-Battery-Monitor/tree/main/.github/workflows
- https://github.com/krisgfx9/Wireless-Device-Battery-Monitor/releases
- https://github.com/krisgfx9/Wireless-Device-Battery-Monitor/issues/4262
- https://github.com/krisgfx9/Wireless-Device-Battery-Monitor/blob/main/docs/marshall.md
- https://github.com/krisgfx9/Wireless-Device-Battery-Monitor/blob/main/docs/wireless-battery-yasb.ps1
- https://github.com/krisgfx9/Wireless-Device-Battery-Monitor/blob/main/docs/yasb.md
- https://github.com/krisgfx9/Wireless-Device-Battery-Monitor/blob/main/installer/THIRD_PARTY_NOTICES.txt
- https://api.github.com/repos/krisgfx9/Wireless-Device-Battery-Monitor
- https://api.github.com/repos/krisgfx9/Wireless-Device-Battery-Monitor/languages
- https://api.github.com/repos/krisgfx9/Wireless-Device-Battery-Monitor/git/trees/HEAD?recursive=1

TrafficMonitor：
- https://github.com/zhongyang219/TrafficMonitor/wiki/插件开发指南
- https://github.com/zhongyang219/TrafficMonitor/blob/master/include/PluginInterface.h
- https://github.com/zhongyang219/TrafficMonitor/blob/master/TrafficMonitor/PluginManager.cpp
- https://github.com/zhongyang219/TrafficMonitor/blob/master/TrafficMonitor/TrafficMonitorDlg.cpp
- https://github.com/zhongyang219/TrafficMonitor/tree/master/PluginDemo
- https://github.com/zhongyang219/TrafficMonitorPlugins/tree/main/PluginTemplate
- https://github.com/zhongyang219/TrafficMonitorPlugins/tree/main/PluginTester

同类项目：
- https://github.com/hiipolf/TrafficMonitor-WDBattery-Monitor-Plugin
- https://api.github.com/repos/hiipolf/TrafficMonitor-WDBattery-Monitor-Plugin
- https://api.github.com/repos/hiipolf/TrafficMonitor-WDBattery-Monitor-Plugin/git/trees/HEAD?recursive=1
- https://github.com/Heisenberg1159/TrafficMonitor-2.4G-Wireless-Battery
- https://github.com/Heisenberg1159/TrafficMonitor-2.4G-Wireless-Battery/blob/main/README.md
- https://github.com/Heisenberg1159/TrafficMonitor-2.4G-Wireless-Battery/blob/main/src/plugin.cpp
- https://github.com/Heisenberg1159/TrafficMonitor-2.4G-Wireless-Battery/blob/main/src/battery_monitor.h
- https://github.com/Heisenberg1159/TrafficMonitor-2.4G-Wireless-Battery/blob/main/src/battery_protocols.h
- https://github.com/Heisenberg1159/TrafficMonitor-2.4G-Wireless-Battery/blob/main/src/hid_device.h
- https://github.com/Heisenberg1159/TrafficMonitor-2.4G-Wireless-Battery/blob/main/src/PluginInterface.h
- https://github.com/Heisenberg1159/TrafficMonitor-2.4G-Wireless-Battery/blob/main/CMakeLists.txt
- https://github.com/Heisenberg1159/TrafficMonitor-2.4G-Wireless-Battery/blob/main/docs/ADDING_A_DEVICE.md
- https://github.com/Heisenberg1159/TrafficMonitor-2.4G-Wireless-Battery/blob/main/docs/AI_PROMPT.md
- https://github.com/Heisenberg1159/TrafficMonitor-2.4G-Wireless-Battery/blob/main/LICENSE
- https://github.com/Heisenberg1159/TrafficMonitor-2.4G-Wireless-Battery/issues/2
