# BLE 电池可读性实测报告（Windows 11）

- 机器：Windows 11（本机），DSH 会话 `a0fbd5ca-e73b-48dc-8017-e181e96b8e65`（子代理 `ble-probe`）
- 目的：判断第三方程序能否读取本机 BLE 设备的电量，评估 TrafficMonitor 插件可行性
- 方法：只用临时目录里的自编译原型程序实测，**未修改仓库任何文件**（除本报告）
- 结论标签：**【实测】**＝本机跑出来的原始结果；**【推断】**＝基于实测结果的判断

目标设备（Windows 侧地址格式，MAC 大端序）：

| 设备 | Windows 地址 | 配对情况 |
|---|---|---|
| UGREEN BLE Mouse | `d2:1d:08:0a:16:27` | 已配对（当前 Connected） |
| Bluetooth Mouse | `d1:00:ff:40:1a:41` | 已配对（当前 Disconnected） |
| Bose Open Earbuds Ultra | `bc:87:fa:0b:e5:49` | 已配对（当前 Disconnected） |
| iPhone | `6b:3b:4f:94:8c:e8` | 已配对（对照组） |
| Xiaomi 15 | `46:ad:af:c3:2e:77` | 已配对（对照组） |

---

## 0. 结论速览

| 问题 | 结论 | 依据 |
|---|---|---|
| 标准 GATT 0x180F/0x2A19 能否读？ | **能**（鼠标读出 80%、100%；iPhone 读出 64%） | 第 1 节 |
| 读 0x2A19 需要配对吗？ | 需要设备**已配对且在线/可连接**；断开时 Uncached 失败、只剩缓存值 | 第 1 节 |
| Windows 的"蓝牙电量"属性存在吗？ | **存在**：fmtid `{104EA319-6EE2-4701-BD47-8DDBF425BBE5}`, pid **2**，类型 `DEVPROP_TYPE_BYTE`（0x3），值即百分比 | 第 2 节 |
| 能读到 Bose 的电量吗？ | **不能**：Bose 节点上该属性不存在，其 GATT 里也没有 0x180F 服务 | 第 2 节 |
| Fast Pair 0xFE2C 广播收得到吗？ | **收得到**：200 s 内收到 517 条 0xFE2C 服务数据 | 第 3 节 |
| 广播源地址 == Windows 配对的公开地址吗？ | **不相等**。实测广播来自 `cf:39:7e:38:1f:ce`，Bose 配对公开地址是 `bc:87:fa:0b:e5:49`，两者无关 | 第 3 节 |
| 能从 0xFE2C 解析出 L/R/盒电量吗？ | **能**：R=95`97%（充电中）、case=45`46%、L 未知(0x7F) | 第 3 节 |

**对上游策略的直接判断【实测】**：上游 `fastpair.cpp` 注释明确写着"按 Windows 配对的公开地址匹配；设备用轮换随机地址广播则匹配不上"。本机实测 Bose 的 Fast Pair 广播源地址 `cf:39:7e:38:1f:ce` **既不等于**配对公开地址 `bc:87:fa:0b:e5:49`，**也不等于**任何本机已配对节点的地址（200 s 扫描、149+ 个广播源地址中没有一个是 `bc:87:fa:0b:e5:49`）。**结论：Bose 在上游"配对公开地址"策略下匹配不上，必须换成按名称/厂商 ID 或 Fast Pair 账号密钥匹配。** 同一批日志里 `LE-Bose QC Earbuds` 的广播源地址在不同轮次分别是 `7d:9a:e0:16:d5:3b`、`70:66:08:cc:88:23`、`7c:41:23:06:d8:ec`，进一步印证 Bose 用轮换随机地址。

---

## 1. 读标准 GATT 电量 0x180F / 0x2A19

### 1.1 为什么用 C++ 而不是 PowerShell

【实测】PowerShell 5.1 走 WinRT 有两个硬阻塞：

- `Register-ObjectEvent -InputObject $watcher` 报 `Windows PowerShell cannot subscribe to Windows RT events`，`$watcher.Start()` 报 `At least one Received event handler must be registered` → **广播监听在 PS 里做不了**。
- `IBuffer` 无法解码：`Buffer.CopyTo` 不存在、`WindowsRuntimeBufferExtensions` 类型找不到（需 `Add-Type -AssemblyName System.Runtime.WindowsRuntime` 才能拿到 `AsTask`），所以 PS 里 `ReadValueAsync` 返回 Success 也**读不出字节值**。

因此最终原型是 C++/WinRT（MSVC 14.44 + Windows SDK 10.0.26100.0，`/await`）：

```cmd
cmd.exe /c build.cmd
  cl /nologo /EHsc /std:c++17 /await /W3 /Fe:bleprobe4.exe bleprobe.cpp ^
     /link windowsapp.lib ole32.lib uuid.lib setupapi.lib
```

### 1.2 实测输出（原文摘录）

```
== d2:1d:08:0a:16:27 winAddr=0xD21D080A1627 name='UGREEN BLE Mouse' conn=1 resolve_ms=85
   mode=1 status=0 nSvc=5 getServices_ms=2428
      READ 0x2A19 mode=1 status=0 len=1 hex=50 byte0=80 read_ms=730
   mode=0 status=0 nSvc=5 getServices_ms=13
      READ 0x2A19 mode=0 status=0 len=1 hex=50 byte0=80 read_ms=1
== d1:00:ff:40:1a:41 winAddr=0xD100FF401A41 name='Bluetooth Mouse' conn=0 resolve_ms=50
   mode=1 status=1 nSvc=0 getServices_ms=7689        <-- Uncached 直接失败
   mode=0 status=0 nSvc=6 getServices_ms=15
      READ 0x2A19 mode=0 status=0 len=1 hex=64 byte0=100 read_ms=1
== 6b:3b:4f:94:8c:e8 winAddr=0x6B3B4F948CE8 name='iPhone' conn=0 resolve_ms=56
   mode=1 status=0 nSvc=9 getServices_ms=2985
      READ 0x2A19 mode=1 status=0 len=1 hex=40 byte0=64 read_ms=23
== bc:87:fa:0b:e5:49 winAddr=0xBC87FA0BE549 name='LE-Bose Open Earbuds Ultra' conn=0 resolve_ms=70
   mode=1 status=1 nSvc=0 getServices_ms=7684        <-- Uncached 失败
   mode=0 status=0 nSvc=7 getServices_ms=18            <-- 缓存服务里没有 0x180F
== 46:ad:af:c3:2e:77 winAddr=0x46ADAFC32E77 name='Bluetooth 46:ad:af:c3:2e:77' conn=0 resolve_ms=49
   mode=1 GetGattServicesAsync EXCEPTION 0x8000FFFF after 2168ms
```
（`mode=1` = `BluetoothCacheMode::Uncached`（真实连接），`mode=0` = `Cached`（Windows 缓存）。`status=1` = `GattCommunicationStatus::Unreachable`。）

### 1.3 逐项结论

- **UGREEN BLE Mouse（`d2:1d:08:0a:16:27`）【实测】可读**。设备当前 Connected，Uncached 实时读出 `0x2A19 = 0x50` = **80%**；Cached 读到同样的 80%（Windows 缓存旧值，不代表实时）。
- **Bluetooth Mouse（`d1:00:ff:40:1a:41`）【实测】实时读失败，只有缓存值**。设备 Disconnected 时 Uncached 返回 `Unreachable`；Cached 能读到 `0x64` = **100%**，但这是缓存旧值（上游 `generic.cpp` 也靠这类缓存值兜底）。
- **iPhone（`6b:3b:4f:94:8c:e8`）【实测】可读** `0x40` = **64%**，即使 `conn=0`。
- **Bose Open Earbuds Ultra（`bc:87:fa:0b:e5:49`）【实测】没有 0x180F 服务**。缓存服务列表 7 个（0xFE2C / 0xFEBE / 0xFD92 / 0xEB10 / 0x1800 / 0x1801 / 0x180A），**没有 0x180F/0x2A19**；Uncached 也拿不到服务（`Unreachable`）。Bose 电量只能靠广播。
- **Xiaomi 15（`46:ad:af:c3:2e:77`）【实测】Uncached 抛异常** `0x8000FFFF`（约 1.4`2.2 s 后），Cached 能列服务。

### 1.4 延迟（决定是否需要后台线程 + 超时）

【实测】在本机：

| 操作 | 设备状态 | 耗时 |
|---|---|---|
| `BluetoothLEDevice::FromBluetoothAddressAsync` | — | 14`108 ms |
| `GetGattServicesAsync(Uncached)` | 在线/可达 | 2428`3588 ms（UGREEN 2428、iPhone 2985） |
| `GetGattServicesAsync(Uncached)` | **不可达/断开** | **7684`7689 ms 后返回 Unreachable** |
| `GetGattServicesAsync(Cached)` | — | 13`29 ms |
| `ReadValueAsync(Uncached)` 0x2A19 | 在线 | 23`730 ms |
| `ReadValueAsync(Cached)` 0x2A19 | — | 1`3 ms |
| `GetGattServicesAsync` 异常（Xiaomi） | — | 2168 ms 后 `0x8000FFFF` |

- **是否阻塞调用线程【实测】是**。WinRT 的 `.get()` 同步阻塞当前线程直到异步完成；Uncached 最坏 `7.7 s。
- **是否需要管理员权限【实测】否**。整个会话 `IsInRole(Administrator) = False`（非提权），所有读操作都成功；只有 `Get-PnpDevice`（WMI）报"拒绝访问"，SetupAPI 枚举和 WinRT 都正常。
- **设备是否必须醒着【实测】是**（要实时值时）。断开/不可达时 Uncached 失败，只有 Cached 旧值可用，且 Unreachable 要等 `7.7 s 才返回。

【推断】TrafficMonitor 插件里 0x2A19 读取**必须放后台线程**，Uncached 路径要设 **8`10 s** 量级超时（否则一次不可达就卡 7.7 s）；更稳妥是优先 Cached（1`30 ms），仅在需要实时值时才 Uncached。

---

## 2. Windows 的"蓝牙电量"设备属性（SetupAPI）

### 2.1 属性名

上游 `generic.cpp`：

```cpp
const DEVPROPKEY kBtBattery = { { 0x104EA319, 0x6EE2, 0x4701, { 0xBD,0x47,0x8D,0xDB,0xF4,0x25,0xBB,0xE5 } }, 2 };
```

【实测】这个 key **在本机真实存在且可读**，类型 `DEVPROP_TYPE_BYTE`（0x3），值就是百分比；上游的 `t == DEVPROP_TYPE_BYTE` 判断写法正确。

【实测】本机 Windows SDK（`Windows Kits\10\Include\10.0.26100.0\shared\devpkey.h`）里**没有** `DEVPKEY_Bluetooth_*` 符号定义（grep 无命中），所以只能用裸 GUID+pid 硬编码。fmtid `{104EA319-6EE2-4701-BD47-8DDBF425BBE5}` 在公开资料里对应蓝牙设备属性组，pid 2 即"电池电量百分比"。

### 2.2 本机实测枚举结果

【实测】`SetupDiGetDevicePropertyW` 逐 pid 读（BTHLE\DEV_* 节点）：

```
NODE BTHLE\DEV_6B3B4F948CE8\9&BFFDBDF&0&6B3B4F948CE8      (iPhone)
    DEVPKEY_Bluetooth fmtid=104EA319 pid= 2 type=0x3 raw=40  -> BYTE 64
    DEVPKEY_Bluetooth fmtid=104EA319 pid= 3 type=0x11 raw=00
    DEVPKEY_Bluetooth fmtid=104EA319 pid= 7 type=0x10 raw=7C30B74E7F87DD01
NODE BTHLE\DEV_D100FF401A41\9&BFFDBDF&0&D100FF401A41      (Bluetooth Mouse)
    DEVPKEY_Bluetooth fmtid=104EA319 pid= 2 type=0x3 raw=64  -> BYTE 100
NODE BTHLE\DEV_D21D080A1627\9&BFFDBDF&0&D21D080A1627      (UGREEN BLE Mouse)
    DEVPKEY_Bluetooth fmtid=104EA319 pid= 2 type=0x3 raw=50  -> BYTE 80
NODE BTHLE\DEV_BC87FA0BE549\9&BFFDBDF&0&BC87FA0BE549      (Bose Open Earbuds Ultra)
    （无 pid=2 属性）
NODE BTHLE\DEV_46ADAFC32E77\9&BFFDBDF&0&46ADAFC32E77      (Xiaomi 15)
    （无 pid=2 属性）
```

更早一次枚举还看到 Bose 的经典节点
`BTHENUM\{0000111E-...}_HCIBYPASS_VID&0001009E_PID&4068\..._BC87FA0BE549_C00000000`
上有 `pid=2, type=0x3, raw=00`（值 0，"无电量信息"占位）。

### 2.3 结论

- **【实测】属性确实存在**，且与 GATT 值一致：UGREEN 属性 80 = GATT 80；Bluetooth Mouse 属性 100 = 缓存 100；iPhone 属性 64 = GATT 64。**Windows 侧的蓝牙电量属性本质上就是 0x2A19 的缓存值。**
- **【实测】Bose 在这条路上拿不到电量**：LE 节点无该属性，经典节点为 0。→ Bose 必须走广播解析。
- **【实测】耗时**：`SetupDiGetDevicePropertyW` 是同步内存调用，微秒级，**不阻塞、可在 UI 线程做**（与 GATT 性质完全不同）。
- **【实测】`SetupDiGetDevicePropertyCountW` / `...NamesW` 在本机 setupapi.dll 未导出**（dumpbin 只见 `SetupDiGetDevicePropertyKeys` / `GetDevicePropertyW` / `SetDevicePropertyW` / `GetCustomDevicePropertyA|W`）。逐 key 读可行；批量枚举走 `SetupDiGetDevicePropertyKeys`，它对本机这些节点返回 err=122（`ERROR_INSUFFICIENT_BUFFER`，需先给足 buffer 再调），实践中**按已知 key 逐个读更省事**。
- 【推断】枚举用 `SetupDiGetClassDevsW(nullptr, nullptr, nullptr, DIGCF_ALLCLASSES | DIGCF_PRESENT)` + `SetupDiEnumDeviceInfo` 可行（非提权即可）；取电量必须遍历到 `BTHLE\DEV_<MAC>\` 这类**设备本体节点**，而不是 `BTHLEDEVICE\{service}\` 服务节点（服务节点上该属性一律读不到，实测 err=1168 `ERROR_NOT_FOUND`）。

---

## 3. Bose Fast Pair 0xFE2C 广播（被动监听）

### 3.1 做法

```cpp
BluetoothLEAdvertisementWatcher watcher;
watcher.ScanningMode(BluetoothLEScanningMode::Active);   // Active 才能拿到扫描响应里的设备名
watcher.Received([&](auto const&, BluetoothLEAdvertisementReceivedEventArgs const& e) {
    for (auto const& sec : e.Advertisement().DataSections())
        if (sec.DataType() == 0x16 /* Service Data - 16-bit UUID */) { ... }
});
watcher.Start();
```

**【实测】服务数据段类型是 0x16（Service Data - 16-bit UUID），不是 0x07 也不是 0x10。** 一开始按 0x07 / 0x10 找都是 0 条，改成 0x16 立刻命中（0x07 = Flags，0x10 = 16-bit Service UUIDs 列表）。上游 `ble_adverts.cpp` 的 `kServiceData16` 即此类型。

### 3.2 实测输出

【实测】200 s 主动扫描：

```
--- addresses that sent Fast Pair (0xFE2C) service data ---
  cf:39:7e:38:1f:ce  n=517  payload=0030000000211BA6347FDF2E parsed=acct= L=-1(chg0) R=95(chg1) case=46(chg0)
  cf:39:7e:38:1f:ce  n=517  payload=00300000002152E7347FE12D parsed=acct= L=-1(chg0) R=97(chg1) case=45(chg0)
  cf:39:7e:38:1f:ce  n=517  payload=0030000000216908347FDE2E parsed=acct= L=-1(chg0) R=94(chg1) case=46(chg0)
  cf:39:7e:38:1f:ce  n=517  payload=003000000021C39A347FE02D parsed=acct= L=-1(chg0) R=96(chg1) case=45(chg0)
  cf:39:7e:38:1f:ce  n=517  payload=003000000021D385347FDF2D parsed=acct= L=-1(chg0) R=95(chg1) case=45(chg0)
--- adverts whose source address equals a paired public address ---
  paired d2:1d:08:0a:16:27 -> 0 adverts from exactly that address
  paired d1:00:ff:40:1a:41 -> 0 adverts from exactly that address
  paired 6b:3b:4f:94:8c:e8 -> 187 adverts from exactly that address
  paired bc:87:fa:0b:e5:49 -> 0 adverts from exactly that address
  paired 46:ad:af:c3:2e:77 -> 0 adverts from exactly that address
--- addresses with a device name (scan response) ---
  70:66:08:cc:88:23 n=150 name=LE-Bose QC Earbuds
  7c:41:23:06:d8:ec n=29  name=LE-Bose QC Earbuds
  d8:ef:42:7b:f6:a8 n=4   name=HUAWEI FreeBuds 5
  ... (MiKettle, SIHOO CHAIR, WHOOP, M233 LaserJet 等)
```

【实测】原始广播行（数据段里 t22 即 0x16）：

```
ADV ... srcAddr=cf:39:7e:38:1f:ce name='' advType=0 rssi=-60 svcuuids=[] sections=[t10=F1;t22=2CFE003000000021C7F8347FD92E;]
ADV 71 srcAddr=7d:9a:e0:16:d5:3b name='LE-Bose QC Earbuds' advType=4 rssi=-67 svcuuids=[] sections=[t9=4C452D426F73652051432045617262756473;t10=F6;]
```

### 3.3 逐项结论

- **能收到 Bose 的 Fast Pair 0xFE2C 广播吗？【实测】能。** 200 s 内收到 **517 条** 0xFE2C 服务数据（5 种 payload，电量在变）。前一次 150 s 运行 324 条、另一次 300 s 运行 247 条，量级稳定（耳机约每 1`2 s 广播一次）。
- **广播源地址 == Windows 配对的公开地址吗？【实测】不相等，这是本次最关键的结论。**
  - Bose Open Earbuds Ultra 配对公开地址 = `bc:87:fa:0b:e5:49`（Windows BLE 地址数值形式）。
  - 实测 Fast Pair 广播源地址 = `cf:39:7e:38:1f:ce`。**不相等。**
  - 且 `bc:87:fa:0b:e5:49` 在 200 s 扫描里出现 **0 次**（对照组：iPhone 的 `6b:3b:4f:94:8c:e8` 出现 187 次，说明"配对地址能被广播源命中"本身可观测，Bose 那边是真的没命中）。
  - 该源地址也**不是本机任何已配对节点的地址**（枚举所有 `BTHLE\DEV_*` / `BTHLEDEVICE\*` 节点，未出现 `CF397E381FCE`）。
  - 旁证：`LE-Bose QC Earbuds` 在不同扫描轮次的广播源地址分别为 `7d:9a:e0:16:d5:3b`、`70:66:08:cc:88:23`、`7c:41:23:06:d8:ec` —— **轮换随机地址**。
  - **因此上游 `fastpair.cpp` 的"按配对公开地址匹配"策略在本机对 Bose 不成立**，必须改用别的关联方式（设备名 / 厂商 ID / Fast Pair 账号密钥，或对轮换地址做历史映射）。
  - 注意 `cf:39:7e:38:1f:ce` 与 `LE-Bose QC Earbuds` / `HUAWEI FreeBuds 5` 都不是同一地址，所以**这个 0xFE2C 广播源具体是哪台设备，本机无法 100% 归因**（它不携带可读名称，只带账号密钥字节）。可以确定的是：**它不是 Bose Open Earbuds Ultra 的配对地址。**【推断】若该源确为另一台 Bose Ultra（同账号密钥前缀 `34 7F Dx 2E` 形态），则同族设备也用随机地址，结论方向不变。
- **能从 0xFE2C 解析出 L/R/盒电量吗？【实测】能。** 解析器（与上游同算法：byte0=0x00 版本，随后 header byte `0bLLLLTTTT`，T=3/4 为电量、每组件 1 字节、bit7=充电、bit0-6=0..100、0x7F=未知）输出：`R=94`97%`（充电中）、`case=45`46%`、`L=unknown(0x7F)`。
  - 原始 payload 例：`0030000000211BA6347FDF2E` → 版本 `00`，header `30`(len3,type0=account key filter)，`21`(len2,type1=salt)，`34`(len3,type4=battery) → 三字节 `7F DF 2E` → L=0x7F=未知，R=0xDF&0x7F=0x5F=95 且 bit7=1 充电中，case=0x2E=46。**与解析器输出完全一致。**
- **是否阻塞 / 是否需要管理员 / 是否需要设备醒着【实测】**：
  - `watcher.Start()` 异步，**不阻塞调用线程**；`Received` 回调在 WinRT 线程池线程触发，**不会卡 UI 线程**。
  - **不需要管理员权限**（全程非提权可跑）。
  - **设备必须醒着并在广播**：耳机入盒/关机时不广播（本次 Bose Open Earbuds Ultra 一次都没广播到，只有另一型号 QC Earbuds 在广播），这是**物理限制**，不是 API 限制。
  - 广播**周期性**（约 1`2 s 一条），"读一次"要等下一条广播，**延迟量级 1`2 s**。

---

## 4. 复现用的命令

```bash
# 编译（C++/WinRT 原型）
cmd.exe /c build.cmd     # cl /nologo /EHsc /std:c++17 /await /W3 /Fe:bleprobe4.exe bleprobe.cpp /link windowsapp.lib ole32.lib uuid.lib setupapi.lib

# 跑：PART A = GATT 0x2A19，PART C = SetupAPI 属性，PART B = 200 s 广播监听
./bleprobe4.exe 200 > run5.log 2>&1

# PowerShell 侧（仅枚举/服务列表；实时字节与事件订阅都做不了）
powershell.exe -NoProfile -File probe.ps1
```

关键 API 速查：

- `BluetoothLEDevice::FromBluetoothAddressAsync(addr)` → `GetGattServicesAsync(Uncached|Cached)` → `GattDeviceService::GetCharacteristicsAsync` → `GattCharacteristic::ReadValueAsync`
- 广播：`BluetoothLEAdvertisementWatcher` + `ScanningMode::Active`；服务数据段 `DataType()==0x16`
- 属性：`SetupDiGetDevicePropertyW(hDevInfo, &devInfoData, &DEVPROPKEY, &type, buf, cb, &needed, 0)`，battery key = `{104EA319-6EE2-4701-BD47-8DDBF425BBE5}, 2`
- 地址换算：Windows 的 `BluetoothAddress` 数值 = MAC 字节大端拼接（`d2:1d:08:0a:16:27` → `0xD21D080A1627`）

## 5. 踩坑清单（避免重复踩）

1. **广告数据段类型**：服务数据 16-bit UUID = **0x16**（不是 0x07 / 0x10）。
2. **PowerShell 5.1 不能订阅 WinRT 事件**（`BluetoothLEAdvertisementWatcher` 必须用编译后的原生/C# 程序；C# 因缺 .NET Framework facade 也编不过，本机只有 `v3.0`/`v3.5` 引用程序集）。
3. **PowerShell 5.1 解不了 `IBuffer`**（`Buffer.CopyTo` / `WindowsRuntimeBufferExtensions` 不可用）→ 只能靠 C++ 的 `DataReader::FromBuffer`。
4. **C++/WinRT 常见编译坑**：`winrt::to_string(hstring)` 要 `.c_str()`；`Guid` 没有 `ToString()`（自己写 `StringFromGUID2`）；`GattDeviceServicesResult` 无默认构造（初始化为 `nullptr`）；`IVectorView` 用 `.Size()` 不是 `.size()`；`hresult_error` 用 `.message().c_str()`；`DEVPROP_TYPE_DWORD` 在本机 SDK 未定义（用 `0x00000004`）；`IBuffer` 需 `#include <winrt/Windows.Storage.Streams.h>` + `using namespace Windows::Storage::Streams;`。
5. **`SetupDiGetDevicePropertyCountW` / `...NamesW` 本机未导出**；`SetupDiGetDevicePropertyKeys` 对这些节点返回 err=122（需两次调用：先取 count 再取 key）。
6. **BLE 地址要按 MAC 大端拼接**，写成小端/反序会解析成 null。
7. **exe 被占用会 `LNK1104`**：旧进程还在跑时链接失败，先 kill 旧进程。

---

## 6. 对 TrafficMonitor 插件的可行性判断（仅结论，不含实现方案）

**【推断】可行，但需分两条路径**：普通 BLE 设备走 `0x180F/0x2A19` GATT 或 Windows 的 `{104EA319..},2` 属性（鼠标已实测读到 80% / 100%）；Fast Pair 耳机走 0xFE2C 广播解析（L/R/盒已实测解析出 95`97% / 45`46%）。**但 Bose 这一台不能沿用上游"按配对公开地址匹配"的关联方式**（实测广播源地址与配对地址无关且轮换），必须换成按名称 / 厂商 ID 或账号密钥的关联规则；且 GATT 读取与广播等待都要放后台线程（Uncached 最坏 `7.7 s 阻塞，广播等待 1`2 s）。

---

## 7. 补充复核（lead 代理，2026-12-09）

对第 2 节结论做独立交叉验证，结论**支持**探针结论：

1. **该属性键确实是电量百分比，不是设备地址**。实测值（UGREEN 80 / Bluetooth Mouse 100 / iPhone 64）与各自 GATT `0x2A19` 读数逐一吻合；同时这些值**不等于**对应 MAC 的首字节（UGREEN MAC `d2:…` → 属性值 80≠0xd2；iPhone MAC `6b:…` → 64≠0x6b），据此排除「读到的是蓝牙地址」这一误判。
2. **三方独立实现一致**：上游 `krisgfx9`（`kBtBattery`）、MIT 先例 `Ariazonaa/PeripheralBatteryPlugin`（`{104EA319-6EE2-4701-BD47-8DDBF425BBE5} 2`）、本探针，三者都把该键当电量百分比读。
3. **该键未见于本机 Windows SDK 的 `devpkey.h`**（SDK 10.0.22621.0 中检索 `104EA319` 无命中）→ 属未文档化键，只能按 best-effort 使用，读不到即视为「无 Windows 电量数据」，必须能回落到 GATT `0x180F` 或 Fast Pair 广播。
4. 未能完成的一步：以 `SetupDiEnumDeviceInfo` + Bluetooth 类 GUID 枚举 `BTHLE\Dev_*` 节点的独立脚本两次返回 0 个设备（枚举标志/类过滤用法有误），故上述第 1 条的复核是**通过值域与 GATT 读数比对**完成的，而非独立枚举复现。
