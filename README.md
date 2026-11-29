# NetworkToolkit Windows x64 v1.5.6

专业中文网络工程师工具箱，目标平台 Windows 10/11 x64，JDK 17，Kotlin + Compose Desktop。

## 首版功能

- 仅筛选以太网 / Ethernet 网卡并通过下拉框选择；静态 IPv4 / 掩码 / 可选网关 / DNS 配置；IP 配置方案独立保存，不绑定网卡，应用时才选择当前网卡
- Ping、Tracert、ARP 扫描（/24 逐地址 ICMP 探测后读取 ARP 缓存）
- DNS 查询、TCP/UDP 合并测试页（左侧 TCP、右侧 UDP）
- TCP/UDP 服务端：TCP 客户端连接/断开状态及来源 IP:端口显示；UDP 来源活动状态显示
- Windows 路由表、IPv4 固定长度子网划分计算
- MAC OUI 厂商查询（内置常见 OUI 示例数据，可通过 `src/main/resources/oui.csv` 扩充 IEEE 数据）
- GitHub Releases 更新检查、便携版下载及 SHA-256 完整性校验；创建 v* 标签后由 GitHub Actions 自动构建并发布 Release
- Ed25519 离线设备绑定授权验证

## 界面与网络测试交互

- 窗口缩小时，左侧导航和右侧内容区域支持纵向滚动；TCP/UDP 测试左右分栏在窄窗口下可横向滚动。
- 网络适配器页仅显示名称以“以太网”或“Ethernet”开头的网卡，并使用下拉框选择，不显示 PowerShell 网卡读取执行结果。
- IPv4 子网页输入原始网段（例如 192.168.1.1/24）和目标前缀（例如 /26），计算可划分子网数量，并列出各子网的网络号、子网掩码、可用地址范围、广播地址和可用主机数。
- TCP 服务端持续跟踪每个客户端连接，显示来源 IP:端口及 `[已连接]` / `[断开连接]`。
- UDP 不存在 TCP 式连接状态；界面以最近 15 秒是否收到该来源的数据报显示活动/超时状态。

## 构建方式（推荐：全程 GitHub Actions，无需本地开发环境）

本项目已配置 GitHub Actions Windows x64 云端构建。你不需要在自己的电脑安装 JDK、Gradle、Kotlin 或 Windows 打包工具。

1. 将本目录中的全部文件上传到 GitHub 仓库根目录（保留 `.github/workflows/windows-build.yml`）。
2. 推送到 `main` 分支后，GitHub Actions 会自动在 Windows Runner 上构建。
3. 也可以进入 GitHub 仓库的 **Actions**，选择 **NetworkToolkit Windows x64 Build and Release**，点击 **Run workflow** 手动构建。
4. 构建成功后，打开该次运行记录页面底部的 **Artifacts**，下载：
   - `NetworkToolkit-Windows-Setup`：Windows 安装版 EXE。
   - `NetworkToolkit-Windows-Portable`：Windows x64 便携版 ZIP。
   - 不生成 SHA256SUMS 文件。
5. 发布正式版本时，推送 `v*` 标签（例如 `v1.5.6`），工作流会构建并把安装版、便携版上传到 GitHub Releases。

整个构建过程在 GitHub 的 Windows Runner 中执行。你自己的电脑只需要浏览器，用来上传源码和下载构建产物。

### 本地构建（可选，不要求）

只有在你以后想本地开发时，才需要 Windows 10/11 x64、JDK 17 和 Gradle 8.10.2。可以运行 `build-windows.ps1`。不需要本地构建也能完成正常发布。

## GitHub Actions 自动构建

1. 将整个目录上传到 GitHub 仓库根目录。推送到 `main` 会自动触发 Windows x64 构建；也可以打开 Actions 手动运行 `NetworkToolkit Windows x64 Build and Release`。
2. 构建结果会出现在该次 Actions 运行记录的 Artifacts。
3. 正式发布：将源码版本号（`Main.kt` 的 `APP_VERSION`、`build.gradle.kts` 的 `version` 和 `packageVersion`）统一更新，然后推送对应标签，例如 `v1.5.6`。
4. 推送 `v*` 标签会自动触发 Windows x64 构建，并将 `NetworkToolkit-Setup.exe` 和便携版 ZIP 上传到 GitHub Releases；手动运行时在 Run workflow 中填写目标 Release 标签。
5. 软件「版本更新」页面会查询 `wongvince/nettool_win1127` 的最新 Release；进入该页面时自动检查，也可手动检查。用户确认后可直接下载便携版 ZIP。

## 离线授权

许可证格式为 `base64url(payload).base64url(signature)`。payload 为：

`DEVICE_ID|EXPIRY_UTC_MILLIS|NetworkToolkit`

永久授权 expiry 使用 `0`。授权签发工具位于 `tools/LicenseIssuer.java`。

### 重要安全说明

当前源码中的公钥是本项目开发阶段的测试公钥，正式发放前必须由你自己生成新的 Ed25519 密钥对，并将新公钥 DER Base64 写入 `Main.kt` 的 `PUBLIC_KEY_B64`。私钥只保存在你自己的离线授权电脑，绝不能上传 GitHub、放进客户端或发给用户。每次更换公钥后都需要重新构建客户端。

生成密钥（需要 OpenSSL）：

```powershell
openssl genpkey -algorithm ED25519 -out license-private.pem
openssl pkey -in license-private.pem -pubout -out license-public.pem
openssl pkey -pubin -in license-public.pem -outform DER | openssl base64 -A
```

将最后输出的 Base64 字符串替换 `PUBLIC_KEY_B64`。签发工具编译：

```powershell
javac .\tools\LicenseIssuer.java
```

签发许可证：

```powershell
java -cp .\tools LicenseIssuer DEVICE_ID 0 .\license-private.pem
```

期限授权请将第二个参数换成 UTC Unix 毫秒时间戳。将输出的许可证字符串交给对应用户。

## 本机数据

IP 配置方案和许可证保存在用户目录 `.networktoolkit`。卸载软件不会自动删除该目录。

## 重要说明 / 首版限制

- 网卡信息读取、系统诊断依赖 Windows PowerShell / CMD。
- 修改 IP 会触发 UAC 管理员授权提示。请先确认选中的网卡名称和参数；错误配置可能导致网络中断。
- ARP 扫描只扫描用户明确填写的 IPv4 /24 网段；只在自己拥有或获准管理的网络中使用。
- UDP 无连接握手，发送成功不能证明远端 UDP 端口开放。
- MAC 厂商识别当前仅提供 OUI 查询入口，尚未内置完整 IEEE OUI 数据库；需后续加入本地 oui.csv 数据文件。
- 版本更新页默认查询 `wongvince/nettool_win1127`；进入页面时自动检查，支持手动检查、下载便携版 ZIP 。下载后需退出软件并解压覆盖便携版目录；当前不静默更新，也不自动覆盖正在运行的程序。
- Windows 安装包需在 Windows runner 上构建。本 ZIP 是完整源码项目，不是已编译 EXE；本执行环境没有 Windows 打包工具链，不能声称已产出并测试 Windows 安装包。

## 首次拿到项目后的建议顺序

1. 先把项目上传到自己的 GitHub 仓库，运行 Actions，下载 Windows x64 构建产物。
2. 首次测试建议使用虚拟机或备用电脑；不要直接在正在远程连接的电脑上测试 IP 修改功能。
3. 激活正式用户前，先生成自己的 Ed25519 密钥对、替换客户端公钥并重新构建。
4. 在 `src/main/resources/oui.csv` 中追加 `六位十六进制OUI,厂商名称`，重新构建即可更新本地厂商库。
5. 当前更新地址已配置为 `wongvince/nettool_win1127`。Release 地址已配置为 `wongvince/nettool_win1127`。


## Windows x64 产物说明

GitHub Actions 工作流会生成并上传两个独立 Artifact：

- `NetworkToolkit-Windows-Setup`：下载后文件名为 `NetworkToolkit-Setup.exe`。
- `NetworkToolkit-Windows-Portable`：下载后解压 ZIP，运行其中的 `NetworkToolkit.exe`（无需安装）。

安装版和便携版均由 Compose Desktop 的 `jpackage` 打包流程生成；便携版会在 app image 中检查 `runtime` 目录，确保包含随应用分发的 Java Runtime。推送 `v*` 标签时工作流会自动创建 GitHub Release 并上传三个发布资产；手动运行工作流则只生成 Actions Artifacts。



## v1.5.0 本地 DPAPI 24 小时试用

- 首次启动在 Windows 10/11 上开始一次 24 小时连续试用；不需要网络或 Cloudflare。
- 试用状态由 Windows DPAPI `LocalMachine` 保护，并以固件 UUID 派生的 SHA-256 指纹作为附加熵和设备绑定。
- 同一份 DPAPI 密文同时写入三个位置：`%ProgramData%\\NetworkToolkit\\trial-local-v1.dat`、`%LOCALAPPDATA%\\NetworkToolkit\\trial-local-v1.dat`、`HKCU\\Software\\NetworkToolkit\\TrialStateLocalV1`。三份必须存在、可读且完全一致。
- 记录包含首次启动时间、最后运行时间及永久到期标记。每次启动会检查时间回拨、设备绑定和记录一致性；24 小时到期后写入 `EXPIRED` 状态。
- 任何记录缺失、读取失败、冲突或 DPAPI 解密失败，均停止试用并要求正式授权；不会把异常当成首次启动。
- 检测到旧 v1.3/v1.4 试用记录时不会重新发放 24 小时，避免升级时自动刷新试用。
- 原正式 Ed25519 授权公钥、许可证格式、设备码和签发工具保持不变。正式授权私钥绝不能放进客户端或上传仓库。

### 本地试用安全边界

这是提高普通重置成本的本地防护，不是不可破解 DRM。拥有管理员/系统控制权的人仍可能删除全部本地副本、恢复系统快照、重装 Windows 或修改客户端程序。DPAPI LocalMachine 不能阻止本机管理员操作。更换主板/固件 UUID、虚拟机 UUID 改变或 Windows CIM 服务不可用时，试用可能要求正式授权。记录损坏或权限不足也会失败关闭，不会自动重新赠送试用。

### 构建与测试建议

Windows 10/11 x64、JDK 17、Gradle 8.10.2：

```powershell
.\\build-windows.ps1
```

或：

```powershell
gradle packageReleaseExe createDistributable
```

首次试用测试请使用备用电脑或全新测试虚拟机。测试关闭重开、重启、断网启动、时间回拨、单份记录缺失、记录损坏、到期和正式许可证激活。不要在唯一生产电脑上删除试用记录做破坏性测试。


## v1.5.2 网络适配器界面调整
- 默认窗口尺寸调整为 1760×1000 dp，适配 1920×1080 屏幕。
- 网络适配器页左右区域各占一半；左侧 IPv4 表单固定显示，右侧方案列表独立滚动。
- 方案卡片每行两个，恢复较大字号，点击卡片即可应用到当前网卡。
- 保留“载入当前配置”按钮；保存成功仅提示“配置方案已保存”。
- 页面显示试用剩余天/时/分/秒倒计时；正式授权显示“授权：已激活 永久”。


## v1.5.6 深蓝科技风网卡与配置方案 UI

- 网络适配器页面左右各占一半，左侧 IPv4 配置固定显示，右侧方案列表独立滚动。
- 方案卡片每行两个，卡片名称前提供方形勾选框；点击卡片内容应用方案。
- 保留“载入当前配置”，并缩小网卡选择控件。
- 试用倒计时和正式授权状态移至“软件授权”页面展示。
- 本版本仅调整界面展示与布局，不修改 DPAPI 试用记录机制或 Ed25519 授权验证逻辑。


## v1.5.6 网卡下拉菜单修正
- 网卡下拉菜单宽度与网卡选择框完全一致，左右边缘对齐。
- 下拉菜单使用深蓝背景和蓝色细边框，单项最小高度 44dp。
- 网卡较多时菜单最高 240dp，并可在菜单内滚动。


## v1.5.7 授权剩余时间显示优化

- 限时授权剩余时间按本地日历月/年显示：例如 `1个月`、`1年`、`1年2个月`。
- 不再把一个月或一年的授权仅显示为 `23小时59分` 一类的时分倒计时。
- 当剩余时间进入到期月份后，继续显示天、小时、分钟倒计时。
- 仅修改授权剩余时间的显示格式；Ed25519 验证、公钥、授权 payload、试用机制及网络工具逻辑不变。


## v1.5.8 更新说明

- GitHub Actions 改为仅手动运行（workflow_dispatch），上传或覆盖 main 分支文件不会自动构建。
- 版本检查和下载地址统一指向 `NNTC-Vince/nettool_windows`。
- 便携版资产识别兼容 `networktoolkit-windows-x64-portable.zip`（小写）及旧名称 `NetworkToolkit-Windows-x64-Portable.zip`。
- 按每个 Release asset 独立解析名称和 `browser_download_url`，不再依赖 JSON 字段排列顺序。
- 下载时跟随 GitHub 重定向，失败时显示 HTTP 状态，并检查下载文件大小。
- 保留安装版与便携版发布，不生成 SHA256SUMS。


## v1.5.9 更新
- 优化 IPv4 方案卡片悬停效果，降低亮度；标题/勾选/删除区域不触发应用，只有配置内容区域点击才应用到当前网卡。
- TCP 服务端执行结果自动滚动到最新消息。
- TCP 收到数据不再逐字输出内容，改为显示本次接收 bit/字节数及累计 bit/字节数；保留客户端已连接/断开连接状态。
