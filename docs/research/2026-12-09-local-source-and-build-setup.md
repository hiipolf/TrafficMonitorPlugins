# 本地取源码与构建环境（插件仓）

本文件记录「把上游源码拉到本地并在本机构建」这条链路的实际做法与已知坑。**规格与实施票见 `docs/spec/wdbm-plugin-spec.md`（tracker #2）。**

## 结论：用哪个 git

这台机器上有两个 git：

| 路径 | 版本 | TLS 后端 | 能否访问 GitHub |
|---|---|---|---|
| `C:\Users\admin\.dsh\dsh-ops\shells\...\winuxcmd\usr\bin\git.exe`（DSH 内置，PATH 优先） | 2.56.0.niugit | 只有 schannel | **不能**，报 `schannel: AcquireCredentialsHandle failed: SEC_E_NO_CREDENTIALS (0x8009030e)` |
| `C:\Program Files\Git\cmd\git.exe`（标准 Git for Windows） | 2.55.0.windows.5 | libcurl-openssl | **能** |

失败点与证书无关：schannel 在当前账号/沙箱下拿不到 TLS 客户端凭据，所以 `sslVerify=false`、`http.version=HTTP/1.1`、`schannelCheckRevoke=false` 都无效——错误发生在握手前。DSH 内置 git 报 `Ignoring unavailable SSL backend 'openssl'`，它根本没有编译 openssl 后端。

**做法**：所有 git 网络操作用标准 git，并显式指定 openssl 后端：

```bash
"/c/Program Files/Git/cmd/git.exe" -c http.sslBackend=openssl <命令>
```

克隆下来的工作副本里已写仓库级配置（`http.sslBackend=openssl`），之后在该目录内用标准 git 就不必每次带 `-c`。但**内置 git 会被这个配置害死**（它不支持 openssl），所以在该副本里一律用标准 git 的绝对路径。

## 工作副本

- 路径：`D:\AI-Data\杂活\TrafficMonitor-WDBattery-Monitor-Plugin`（工作区之外的兄弟目录，克隆时需越出工作区写入沙箱）
- `origin` → `hiipolf/TrafficMonitor-WDBattery-Monitor-Plugin`（自己的 GPL-3.0 fork，430 个跟踪文件，HEAD `8e7c79c`）
- `upstream` → `krisgfx9/Wireless-Device-Battery-Monitor`（上游；GitHub 元数据确认 fork 关系与 GPL-3.0 许可）
- 推送链路已验证：`gh auth setup-git` 写入凭据助手（`gh auth git-credential`），`git push --dry-run origin main` 返回 `Everything up-to-date`
- 布局：`src` 56 项、`src/drivers` 158 项、`tests` 112 项、`lang`、`installer`、`native`、`res`、`scripts`

## 构建工具链现状

| 工具 | 状态 |
|---|---|
| MSVC（VS 2022 Community，`cl.exe` 19.44.35230 x64） | **可用**，`vcvars64.bat` 正常（已实测编译+链接+运行一个返回 42 的程序） |
| MSBuild | 可用（`C:\Program Files\Microsoft Visual Studio\2022\Community\MSBuild\Current\Bin\MSBuild.exe`） |
| MinGW-w64 / g++ | **没有**（`build.bat` 与 Makefile 跑不了） |
| CMake | **没有**（`CMakeLists.txt` 那条线跑不了） |

结论：本机只能走 **MSVC 线**。这正好是插件产物线要用的那条（Q14=A：MSVC x64 DLL），上游 `build-msvc.bat` 也在本机可用——但它要求版本号严格为 `MAJOR.MINOR.PATCH`，传 `0.0.0-dev` 会被 `scripts/generate-version.ps1` 拒掉，要写 `0.0.0`。

## 上游测试怎么跑

上游 `Makefile` 的 `test` 目标依赖 g++，本机没有。替代做法：用 `cl.exe` 单独编译那些**独立可执行**的便携测试（风格是 `assert` + `main`），例如：

```bat
cl /nologo /std:c++17 /EHsc /W3 /MT /Isrc tests\refresh_policy_test.cpp /Febuild_msvc_test\refresh_policy_test.exe
build_msvc_test\refresh_policy_test.exe
```

已实测通过三个：`refresh_policy_test`、`reading_freshness_test`、`device_aliases_test`。这三个正好覆盖规格缝 1 所依赖的语义（轮询节奏、新鲜度、别名）。

## 坑清单

- `cmd.exe /c` 在 MSYS bash 里必须加 `MSYS_NO_PATHCONV=1 MSYS2_ARG_CONV_EXCL='*'`，否则路径被改写。
- `for %%t in (a b c)` 写在 `cmd /c "..."` 单行里会报 `%%t was unexpected at this time.`——写成 `.bat` 文件再调用。
- 路径含中文（`D:\AI-Data\杂活\...`）在 cmd 里可用，但在 MSYS bash 里要写成 `D:/AI-Data/杂活/...`。
- 上游没有 MSVC 的插件工程；本规格的插件产物线需要新建 `.vcxproj`（先例：下载页文档仓 `Plugins/PluginTemplate/PluginTemplate.vcxproj` 与 `Plugins/Battery/`）。
- 写工作区之外的兄弟目录需要 `sandbox_permissions: danger-full-access`；工作区内则用 `ops_*` 与 `tools.write`/`tools.edit`。
