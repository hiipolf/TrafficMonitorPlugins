# WDBattery 插件：范围收窄与验收基线

本文件是 `hiipolf/TrafficMonitor-WDBattery-Monitor-Plugin#1`（grilling 结论）的落地副本，供 `/to-spec` 读取。**写规格时必须按本文件划线，不得把用户原话「相关功能均保留」回读为「全部实现」。**

- 规格正文：`docs/spec/wdbm-plugin-spec.md`，已发布为 tracker issue `hiipolf/TrafficMonitor-WDBattery-Monitor-Plugin#2`（kind=spec，label=ready-for-agent）。
- 需求票 `#1` 已挂为 `#2` 的子票；实施票挂在 `#2` 下面。
- 实施票（9 张纵向切片，已发布并设好原生阻塞边）：
  - `#3` 插件骨架：宿主能加载 WDBatteryPlugin.dll，8 个空 slot 显示「—」（无阻塞）
  - `#4` 一台 BLE 设备的电量出现在 slot 1（被 #3 阻塞）
  - `#5` 槽位绑定：在选项框里把设备指派给 slot，并写入配置（被 #4 阻塞）
  - `#6` 悬停 tooltip 汇总所有已绑定的 slot（被 #5 阻塞）
  - `#7` 别名与忽略列表（被 #5 阻塞）
  - `#8` 2.4 GHz 四家厂商驱动与通用 HID 电池 usage 编入插件（被 #4 阻塞）
  - `#9` Fast Pair 多设备：Bose 耳机左右耳与充电盒分别显示（被 #5 阻塞；labels bug/enhancement/ready-for-agent）
  - `#10` 发布线：MSVC x64 的 WDBatteryPlugin.dll 与 zip，以及下载页条目（被 #8、#9 阻塞）
  - `#11` 与两个同题 MIT 先例并排对比的验收（被 #8、#9、#10 阻塞）

用户原话（出处：本会话 2026-12-09 09:00）：

> https://github.com/zhongyang219/TrafficMonitorPlugins- 插件开发文档对 krisgfx9/Wireless-Device-Battery-Monitor 改造成TrafficMonitor的Plugins插件，相关功能均保留

## 保留（本期交付）

- 电量读取：通用 HID 电池 usage 层 + Logitech / SteelSeries / Razer / Corsair 四家厂商驱动 + BLE 三通道（0x180F GATT、Fast Pair 广播、Windows 设备属性）
- 多设备 8 槽位模型，item id 固定为 `wdbm_slot_1`…`wdbm_slot_8`，类别与绑定设备为槽位属性
- 悬停详情（插件级 tooltip 汇总：名称/类别/来源/电量/充电态/最后读取时间）
- 拔插刷新与新鲜度标记（复用 `reading_freshness.h`）

## 推迟（本期不做）

- 低电告警阈值与通知
- 电量历史 / 曲线 / dashboard
- 耗尽预估

## 放弃（宿主模型不适用）

- CLI、状态 JSON、dump
- 托盘、气泡、开机自启、安装器、自动更新
- 20 种语言（降级为中/英）
- 厂商品牌配色
- 仪表盘与独立窗口
- 请求支持上报

## 验收基线

1. 功能清单逐项通过。
2. 与两个同题 MIT 先例在本机同批设备上并排对比：
   - `Ariazonaa/PeripheralBatteryPlugin`（PR 197）
   - `Heisenberg1159/TrafficMonitor-2.4G-Wireless-Battery`（PR 196）
3. 差异化硬证据：Bose Open Earbuds Ultra 的 L / R / case 电量只有本插件读得出。
4. 2.4G 驱动标「已实现未实测」：只要求能编译、能加载、不崩，不作验收闸口；README 两栏声明「已实测 vs 移植未实测」。

## 关键实现约束

- 宿主在插件加载时枚举 `GetItem(index)` 直至 nullptr，显示项集合加载后固定；item id 全局唯一。
- `DataRequired()` 在 UI 线程约每秒调用一次 → 全部 HID/GATT/广播 I/O 放后台线程（固定间隔轮询 + 带时间戳快照），UI 线程只读快照。
- 插件配置写 `plugins\WDBatteryPlugin.ini`；上游注册表只读作默认值（单向兼容）。
- 全部配置在宿主 `ShowOptionsDialog` 内完成：设备列表 + 8 槽位绑定 + 忽略列表 + 别名。
- 核心抽取边界：插件侧给 `battery_history::KeysAtStartup()` 返回空集的桩，UI/app 编译单元排除出插件产物，`seenBefore` 语义本期无关；`report::DumpExtras()` 不进插件。
- 构建：fork 新增插件端口目录 + MSVC x64 `WDBatteryPlugin.dll` 产物线（独立 `plugin-build.yml`），上游 BatteryHub.exe 构建线原样保留。

## 交付落点

- 插件源码与 DLL：本仓 `hiipolf/TrafficMonitor-WDBattery-Monitor-Plugin`（GPL-3.0）
- 下载页条目 PR：`hiipolf/TrafficMonitorPlugins` → upstream `zhongyang219/TrafficMonitorPlugins`（MIT 仓不放上游 GPL 代码）
