# 规格：把 Wireless-Device-Battery-Monitor 改造成 TrafficMonitor 插件

> 本规格由 `/to-spec` 生成，依据 grilling 第 1–5 轮（Q1–Q25）的全部拍板结论，以及 `docs/spec/wdbm-plugin-scope.md` 的范围划线。
> 用户原话（出处：本会话 2026-12-09 09:00）：
> > https://github.com/zhongyang219/TrafficMonitorPlugins- 插件开发文档对 krisgfx9/Wireless-Device-Battery-Monitor 改造成TrafficMonitor的Plugins插件，相关功能均保留

## Problem Statement

Windows 用户在任务栏上只能看到网速、CPU、内存这些系统指标，看不到自己无线外设（蓝牙耳机、蓝牙鼠标、2.4G 接收器键盘/鼠标）的电量。要看电量通常得装厂商软件，或者装一个独立托盘应用——但独立托盘应用会多一个常驻进程、多一个托盘图标，还和已有的任务栏信息割裂。

上游 `krisgfx9/Wireless-Device-Battery-Monitor`（应用名 BatteryHub）已经把这件难事做完了：约 119 个厂商/系列的 2.4G 私有协议驱动、一套通用 HID 电池 usage 读取、BLE GATT 0x180F 读取、Fast Pair 0xFE2C 广播监听、Windows 蓝牙电量设备属性读取。它是一个独立的 Win32 托盘应用（widget/dashboard/CLI/20 种语言/installer/自启/自动更新），**不是** TrafficMonitor 插件，无法直接放进 TrafficMonitor 的插件目录。

仓库里已经有两个同题的先例（均 MIT，且都已进了下载页）：`Ariazonaa/PeripheralBatteryPlugin`（PR 197）与 `Heisenberg1159/TrafficMonitor-2.4G-Wireless-Battery`（PR 196）。它们都能显示电量，但都没有把 BLE 三通道（标准 GATT 0x180F、Fast Pair 广播、Windows 设备属性）做进去——在本机实测里，Bose Open Earbuds Ultra 的左右耳与充电盒电量只有能把 BLE 广播做进去的实现才读得到（上游 `fastpair.cpp` 按配对公开地址匹配广播，而实测广播地址随机轮换，公开地址匹配必然失败，必须改成「用户绑定一次 + 按名字/厂商 ID 持续匹配」）。

## Solution

在 GPL-3.0 的 fork `hiipolf/TrafficMonitor-WDBattery-Monitor-Plugin` 里新增一条**插件产物线**：复用上游的驱动层与协议层，新增一个宿主适配层与一个呈现核心，产出 TrafficMonitor 插件 `WDBatteryPlugin.dll`（x64），随 TrafficMonitor 加载。

插件在宿主里表现为 **8 个固定槽位**（item id `wdbm_slot_1`…`wdbm_slot_8`），用户在宿主选项框里把设备绑到槽位上；每个槽位显示该设备的电量（`82%`、`⚡82%`、`—`、`?`），鼠标悬停时插件级 tooltip 汇总所有槽位（名称/类别/来源/电量/充电态/最后读取时间）。

上游代码原样保留，BatteryHub.exe 的三条既有构建线（CMake / `build.bat` / `build-msvc.bat`）不动；插件走独立的 `plugin-build.yml`（MSVC x64），产出 DLL + release zip。

## User Stories

1. As a Windows 用户, I want 在 TrafficMonitor 任务栏上直接看到无线外设电量, so that 我不用再装厂商软件或常驻托盘应用。
2. As a Windows 用户, I want 插件装进 TrafficMonitor 的 `plugins` 目录就能用, so that 我不需要配置任何额外启动项。
3. As a Windows 用户, I want 任务栏上为每台设备显示一个独立条目, so that 我能一眼区分耳机和鼠标。
4. As a Windows 用户, I want 充电中的设备显示充电符号, so that 我一眼知道它插着电而不是电量掉到 82%。
5. As a Windows 用户, I want 未绑定的槽位显示「—」而不是空白或报错, so that 界面不会出现看不懂的空位。
6. As a Windows 用户, I want 设备电量读不到时显示「?」而不是 0%, so that 我不会把「没读到」误当成「没电了」。
7. As a Windows 用户, I want 鼠标悬停在插件上时看到所有设备的详情, so that 我不用逐个点开每个条目。
8. As a Windows 用户, I want 悬停详情里看到设备名称和类别, so that 我知道哪一行是哪台设备。
9. As a Windows 用户, I want 悬停详情里看到数据来源（2.4G 接收器 / 蓝牙 GATT / Fast Pair 广播 / Windows 设备属性）, so that 我能判断哪个读数更可信。
10. As a Windows 用户, I want 悬停详情里看到最后读取时间, so that 我能判断这个数字是不是很久以前的旧值。
11. As a Windows 用户, I want 数据陈旧时能看出来, so that 我不会按一个 20 分钟前的数字做判断。
12. As a Windows 用户, I want 在 TrafficMonitor 的插件设置里完成全部配置, so that 我不用去翻配置文件。
13. As a Windows 用户, I want 在设置里看到当前能发现的全部设备列表, so that 我知道哪些设备可以绑。
14. As a Windows 用户, I want 把设备拖/选到某个槽位上, so that 槽位顺序符合我的习惯。
15. As a Windows 用户, I want 设备槽位绑定在重启 TrafficMonitor 后仍然有效, so that 我不用每次重配。
16. As a Windows 用户, I want 槽位 id 与设备名解耦（固定 `wdbm_slot_1`…`wdbm_slot_8`）, so that 我改设备名不会让历史配置/宿主记录错位。
17. As a Windows 用户, I want 给设备起别名（如「办公耳机」）, so that 任务栏上显示的是我认得出的名字。
18. As a Windows 用户, I want 忽略掉某些设备（如我插着电的桌充）, so that 它们不占用我的槽位。
19. As a Windows 用户, I want 通用 HID 电池 usage 的设备（不挑厂商）都能读, so that 我不用为每个型号找驱动。
20. As a Windows 用户, I want Logitech 接收器下的鼠标/键盘能读电量, so that 我最常用的设备有电量显示。
21. As a Windows 用户, I want SteelSeries 设备能读电量, so that 我的游戏外设也能显示。
22. As a Windows 用户, I want Razer 设备能读电量, so that 我的游戏外设也能显示。
23. As a Windows 用户, I want Corsair 设备能读电量, so that 我的游戏外设也能显示。
24. As a Windows 用户, I want 标准 BLE GATT 0x180F/0x2A19 的蓝牙鼠标耳机能读电量, so that 没有厂商私有协议的蓝牙设备也支持。
25. As a Windows 用户, I want 通过 Windows 蓝牙电量设备属性也能读到电量, so that 系统已经知道电量的设备能立刻显示。
26. As a Windows 用户, I want Fast Pair 耳机的左右耳与充电盒分别显示电量, so that 我知道该给哪只耳机充电。
27. As a Windows 用户, I want 自己把 Fast Pair 广播和设备配对一次, so that 广播地址轮换也不影响持续显示。
28. As a Windows 用户, I want 配对之后插件按名字/厂商 ID 持续认出这台设备, so that 我不用反复绑定。
29. As a Windows 用户, I want 一台设备在多个槽位不重复占用, so that 8 个槽位显示 8 台不同设备。
30. As a Windows 用户, I want 拔掉接收器/断开蓝牙后条目立刻反映断开, so that 我知道设备现在不在线。
31. As a Windows 用户, I want 设备重新接上后能自动回来, so that 我不用重新绑定。
32. As a Windows 用户, I want 任务栏不因为某个设备读不出来而卡住, so that 整个 TrafficMonitor 依然流畅。
33. As a Windows 用户, I want 蓝牙设备不可达时插件不会长时间卡顿, so that 我的网速显示不受影响。
34. As a Windows 用户, I want 插件在没有蓝牙/没有无线设备时安静地什么都不显示, so that 它不添乱。
35. As a Windows 用户, I want 宿主加载插件时立刻拿到 8 个条目, so that 任务栏布局一次成型、不闪烁。
36. As a Windows 用户, I want 每个条目的 id 全局唯一, so that 它和别的插件不打架。
37. As a Windows 用户, I want 插件在没有管理员权限的普通会话下也能工作, so that 我不用提权。
38. As a Windows 用户, I want 安装包只包含一个 DLL, so that 升级/回滚很简单。
39. As a Windows 用户, I want release 提供可直接下载的 zip, so that 我不用自己编译。
40. As a Windows 用户, I want 在下载页看到插件并知道它跟上游 BatteryHub 是什么关系, so that 我知道装的是同一个项目。
41. As a 上游维护者, I want 插件改动不侵入上游应用代码, so that BatteryHub.exe 继续按原样发布。
42. As a 上游维护者, I want 上游自带的 120+ 个测试继续能跑, so that 插件改造不会悄悄破坏既有行为。
43. As a 下载页维护者, I want 下载页只写插件说明与链接, so that MIT 仓库里不出现 GPL 代码。

## Implementation Decisions

### 交付落点与许可

- 插件源码、构建与发布全部在 `hiipolf/TrafficMonitor-WDBattery-Monitor-Plugin`（GPL-3.0，与上游同许可）。上游 `krisgfx9/Wireless-Device-Battery-Monitor` 是 GPL-3.0-or-later，GPL 代码不得进入 MIT 许可的下载页/文档仓库。
- 下载页/文档仓库（`hiipolf/TrafficMonitorPlugins` → upstream `zhongyang219/TrafficMonitorPlugins`）只提交一条下载页条目与插件说明，指向 GPL fork 的 release。

### 宿主契约（TrafficMonitor ITMPlugin / IPluginItem，API 版本 8）

- 插件导出一个 `TMPluginGetInstance()`，返回实现 `ITMPlugin` 的对象；宿主在**加载时**顺序调用 `GetItem(index)` 直到返回 `nullptr`，因此条目集合在加载后固定为 8 个，插件不得在运行期增减条目。
- 8 个条目的 id 是固定串 `wdbm_slot_1`…`wdbm_slot_8`，与设备名、绑定顺序解耦；id 全局唯一，不与其它插件冲突。
- `DataRequired()` 由宿主在 **UI 线程**约每秒调用一次。它**不得**做 HID/GATT/广播 I/O——所有设备 I/O 在后台线程完成，`DataRequired()` 只读取后台线程产出的带时间戳快照。
- `GetItemValueText()` 被宿主高频调用，同样只能读快照，不得触发 I/O。条目文本形如 `82%`、`⚡82%`（充电中）、`—`（未绑定）、`?`（读到设备但拿不到电量）。
- 悬停详情用插件级 `GetTooltipInfo()`（宿主只提供这一个入口，不是每条目一个），内容汇总所有已绑定槽位：设备显示名、类别、来源、电量、充电态、最后读取时间与新鲜度状态。
- 选项框用 `ShowOptionsDialog(void* hParent)`，返回 `OR_OPTION_CHANGED` / `OR_OPTION_UNCHANGED`。
- 宿主通过 `OnExtenedInfo(ITMPlugin::EI_CONFIG_DIR, ...)` 给出配置目录（`...\plugins\`），插件据此定位自己的 ini。
- 不使用自绘（`IsCustomDraw()` 保持 false）：宿主只支持文本/矩形/直线/位图/图标原语，自绘换不来额外信息量。

### 模块与分层

新增三层，落在既有上游代码之上：

1. **设备状态与驱动层（复用上游，不改）** —— 既有 HID 枚举、通用 HID 电池 usage 读取、Logitech/SteelSeries/Razer/Corsair 四家厂商驱动、BLE GATT 读取、Fast Pair 广播解析、Windows 蓝牙设备属性读取，各驱动继续通过既有的 `PollContext` 语义工作（认领 vid/pid、稳定 key `base#2`、去重）。既有 120+ 个独立测试原样继续跑。
2. **插件壳（新增）** —— 实现 `ITMPlugin` 与 `IPluginItem` 的薄适配层：条目枚举、id/名称、值文本、tooltip、选项框入口、配置目录接收。它不含业务逻辑。
3. **呈现核心（新增，纯逻辑）** —— 把「一批设备状态 + 槽位绑定 + 别名 + 忽略列表 + 每设备最后读取时间」变成「每个槽位的显示状态（值文本、标签、来源、新鲜度）+ tooltip 文本」。这一层不碰 Win32 设备 API、不碰宿主接口，可独立测试。

### core 抽取边界（Q22=A）

- 上游 `src/devices.cpp` 只有两处耦合 UI 层：`battery_history::KeysAtStartup()` 与 `report::DumpExtras()`。
- 插件侧给 `battery_history::KeysAtStartup()` 一个**返回空集的桩**，并把 UI/app 编译单元（窗口、托盘、dashboard、dialog）排除出插件产物；`seenBefore` 语义本期与插件无关。
- `report::DumpExtras()` 不进插件。
- 上游代码本身不被修改（增量式改造：插件壳 + core 抽取）。

### 轮询与快照语义（Q23=A）

- 后台线程按固定间隔轮询设备，产出带时间戳的快照；UI 线程只读快照。
- 轮询节奏复用上游既有的 `refresh_policy.h`（签到/恢复/到达三种模式的追加延迟），保持与上游一致的「不因为首次没读到就放弃」行为。
- 新鲜度判定复用上游既有的 `reading_freshness.h`（延迟阈值 3 分钟、陈旧阈值 10 分钟，且随轮询间隔放大；只有「已连接、未休眠、百分比合法」的样本才刷新时间戳）。
- 每次轮询都带超时，BLE 不可达时按超时返回，不阻塞 UI 线程。

### 显示约定（Q24=A）

- 条目值文本：`82%`（正常）、`⚡82%`（充电中）、`—`（槽位未绑定）、`?`（设备在线但电量读不到）。
- tooltip（插件级，单入口）逐槽位汇总：显示名（别名优先）、类别（鼠标/耳机/键盘/手柄/手机/麦克风/音箱/其他）、来源、电量、充电态、最后读取时间、新鲜度状态。

### 槽位模型与配置（Q18=A、Q19=A、Q15=C）

- 8 个固定槽位；槽位的属性是「类别 + 绑定设备」，未绑定显示「—」。
- 用户在宿主选项框内完成全部配置：设备列表、8 槽位绑定、忽略列表、别名。
- 插件自身配置写在 `plugins\WDBatteryPlugin.ini`；若检测到上游已安装，其注册表项**只读**作为默认值导入（单向兼容：上游读不到插件配置，插件也不回写上游）。
- ini 结构在 README 说明。

### 构建与发布（Q14=A、Q20=A）

- fork 新增插件端口目录与 MSVC x64 DLL 产物线，产出 `WDBatteryPlugin.dll` + release zip。
- 插件构建走独立工作流 `plugin-build.yml`；上游三条既有工作流（CMake / `build.bat` / `build-msvc.bat`）原样保留，`BatteryHub.exe` 产物线不变。
- 两条产物线并存于同一个 fork。

### 差异化与验收口径（Q16=B、Q25=A）

- 差异化硬证据：Bose Open Earbuds Ultra 的左耳/右耳/充电盒电量只有本插件读得出（两个 MIT 先例读不出）。
- 2.4G 厂商驱动在本机**无法实测**（本机没有 2.4G 接收器），因此 README 用两栏声明：「已实测」与「移植未实测」。2.4G 只要求能编译、能加载、不崩，**不作为验收闸口**。
- 实测设备基线：UGREEN BLE 鼠标、Bluetooth Mouse、Bose Open Earbuds Ultra、Xiaomi 15、iPhone、MatePad Pro 5G。

## Testing Decisions

**什么算好测试**：只测外部可观察行为，不测实现细节。断言「给定输入状态 → 输出文本/绑定结果是什么」，不断言「内部调了哪个函数」「字段怎么存的」。

### 缝 1（新增，最高的一条）：呈现核心

- 位置：设备状态 + 槽位绑定 + 别名 + 忽略列表 + 每设备最后读取时间 → 每槽显示状态 + tooltip 文本。
- 覆盖：值文本四种形态（`82%` / `⚡82%` / `—` / `?`）；别名优先于原始名；忽略列表设备不出现在任何槽位与 tooltip；一设备只占一槽；8 槽位上限与未绑定；tooltip 逐槽聚合（名称/类别/来源/电量/充电态/最后读取时间）；新鲜度状态（fresh/delayed/stale/unknown）随时间推移变化。
- 前置事实：上游既有 `tests/reading_freshness_test.cpp`、`tests/device_aliases_test.cpp` 已经覆盖新鲜度与别名的纯逻辑，缝 1 直接复用其语义作为预期值来源。

### 缝 2（新增）：宿主适配层（进程内假宿主）

- 用一个进程内的假宿主实现宿主侧调用序列：加载时连续取条目直到 `nullptr`、周期性调 `DataRequired()`、读条目文本、读 tooltip。
- 覆盖：条目集合恰为 8 个且加载后固定；id 唯一且为 `wdbm_slot_1`…`wdbm_slot_8`；`DataRequired()` 不触发设备 I/O（用可观测的调用计数/桩证明）；条目文本与 tooltip 与快照一致；选项框入口返回正确的 `OptionReturn`。
- 先例：本仓库的 `Plugins/PluginTemplate` 给出条目与选项框的最小实现范式；假宿主本身是本规格新增的测试装置。

### 缝 3（新增）：配置 ini 往返

- 位置：槽位绑定、别名、忽略列表、类别 → 写 `plugins\WDBatteryPlugin.ini` → 读回。
- 覆盖：往返后绑定/别名/忽略列表完全一致；缺文件时用内置默认（上游注册表只读导入的默认值）；损坏行被跳过而不导致整体失败；未知字段被忽略。

### 复用的既有测试（不新增缝）

- 上游 120+ 个独立 assert 风格测试（driver 协议解析、Fast Pair 流、refresh policy、reading freshness、aliases、history model 等）继续按原样通过——这是「上游代码不动」的回归保证。
- 缝 1/2/3 与上游测试共用同一套风格：独立可执行文件 + `assert`，不进 CTest/CMake 的插件侧统一套件。

## Out of Scope

### 本期推迟（不在规格内）

- 低电告警阈值与通知。
- 电量历史、曲线、dashboard。
- 耗尽预估（runtime/charge estimate）。

### 本期放弃（宿主模型不适用）

- CLI、状态 JSON、dump 输出。
- 托盘、气泡、开机自启、安装器、自动更新。
- 20 种语言（本期只做中/英）。
- 厂商品牌配色。
- 仪表盘与独立窗口。
- 请求支持（support request）上报。

### 其他明确排除

- 不修改上游 `krisgfx9/Wireless-Device-Battery-Monitor` 的代码与行为；不改 `BatteryHub.exe` 产物线。
- 不在 MIT 的下载页/文档仓库放任何上游 GPL 代码。
- 本期不编入全部 158 个厂商驱动，只做通用 HID 电池 usage + 四家厂商。
- 不做自绘（`IsCustomDraw`）与宿主绘制原语的深度使用。
- 不做跨设备电量同步、云端上报、账号体系。

## Further Notes

- **仓库与 tracker**：规格、实施票与下载页条目 PR 的落点见 `docs/spec/wdbm-plugin-scope.md`；tracker 为 `hiipolf/TrafficMonitor-WDBattery-Monitor-Plugin`（本账号有 admin，12 个技能标签齐备）。
- **词汇与决策**：本规格使用的规范术语见根目录 `GLOSSARY.md`（slot / slot binding / snapshot / freshness / tooltip / poll context / presentation core / plugin shell）；三条不可轻改的决策见 `docs/adr/`（0001 宿主只读快照、0002 八个固定且由用户绑定的槽位、0003 GPL fork 出插件）。写实施票与代码时用这些词，不要另造同义词。
- **本地尚无源码工作副本**：本机 `git clone`/`ls-remote` GitHub 报 `schannel: AcquireCredentialsHandle failed: SEC_E_NO_CREDENTIALS`，此前所有上游源码都是通过 `gh api` 读取的。开工第一步必须先解决本地取源码（换 SSL 后端，或用 `gh api` 拉 tarball 解包），否则无法编译与测试。
- **先例张力要正面回应**：两个 MIT 先例已经在下载页上，插件的差异化（BLE 三通道 + Fast Pair 多设备 + Bose L/R/case）必须在 README 与下载页条目里明确说清楚，否则会被当成重复品。
- **Fast Pair 的地址事实**：实测广播源地址与配对公开地址不同且轮换，上游按公开地址匹配的逻辑在本机必然失败；本插件按 Q11 走「用户手动绑定一次 + 按名字/厂商 ID 持续匹配」，这是与上游行为有意为之的差异，必须在规格与实现里显式标注。
- **上游 MIT/GPL 边界**：本 fork 保持 GPL-3.0；下载页仓库保持 MIT，两者只通过链接与说明关联。
