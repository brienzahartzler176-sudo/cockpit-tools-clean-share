# 安装反重力和 Cockpit Tools Clean

[中文视频教程（MP4）](https://github.com/brienzahartzler176-sudo/cockpit-tools-clean-share/releases/download/clean-v1.7.2/Cockpit.Tools.Clean_1.7.2_zh-CN.mp4) · [下载 Windows x64 便携版](https://github.com/brienzahartzler176-sudo/cockpit-tools-clean-share/releases/download/clean-v1.7.2/Cockpit.Tools.Clean_1.7.2_x64-portable.zip) · [返回首页](../README.md)

把这页发给能操作目标电脑的 Agent，附上这一句。

> 请按这页安装并打开简体中文反重力和 Cockpit Tools Clean。先识别系统，已装的能用就复用。需要我登录 Google 时提醒我。若版本与汉化包不匹配，请保留现有版本并告诉我。

**反重力**是 Google 的 AI 编程工具，可以帮你读、写和改代码。**Cockpit Tools Clean** 是去掉推广的账号管理工具，用来查看额度、切换账号和启动反重力。

- **Windows x64** 可使用当前的一键部署包。[Windows 一键包](#windows)
- **macOS、Linux 和 Windows ARM64** 可按本机系统与架构安装官方反重力，再检查汉化适配。Cockpit Tools Clean 可从源码构建。[其他平台步骤](#其他平台)

## 流程图

```mermaid
flowchart TD
    A["识别系统和架构"] --> B{"已装反重力桌面版？"}
    B -->|"已装"| D{"汉化适配吗？"}
    B -->|"没装"| C["安装对应的 Google 官方版"]
    C --> D
    D -->|"有匹配版本"| E["应用或复用简体中文"]
    D -->|"待适配"| F["打开原版并告知当前状态"]
    E --> G["确认窗口已打开"]
    F --> G
    G --> H["按需打开 Cockpit Tools Clean"]
```

## 其他平台

1. 先确认系统、CPU 架构和现有反重力版本。缺少客户端时，从 Google 下载适合本机的 **Antigravity App** 并打开。[Google 官方下载](https://antigravity.google/download)
2. 核对社区汉化项目的说明是否匹配系统、架构和已装版本。能匹配时按项目说明备份、应用并打开确认。汉化待适配时先打开官方版，告诉用户当前状态。[社区汉化项目](https://github.com/yiheng8023/antigravity-chinese)
3. 需要 Cockpit Tools Clean 时，使用此仓库源码和对应系统的构建依赖。确认打开的是 Cockpit Tools Clean。[源码构建说明](../README.md#从源码构建) · [Tauri 构建依赖](https://v2.tauri.app/start/prerequisites/)

首次登录由使用者在 Google 官方页面完成。

## Windows

此包适用于 Windows 10/11 x64。解压后按下方命令运行。它只负责反重力，Cockpit Tools Clean 另行下载。脚本会检测本机，缺少时安装 Google Antigravity 桌面版 2.43.0，再应用随包提供的简体中文 v3.3.77 并打开窗口。[部署 ZIP](https://github.com/brienzahartzler176-sudo/cockpit-tools-clean-share/releases/download/clean-v1.7.2/Antigravity.Windows.Setup_1.1.0.zip) · [部署包 SHA-256](https://github.com/brienzahartzler176-sudo/cockpit-tools-clean-share/releases/download/clean-v1.7.2/ANTIGRAVITY-SETUP-SHA256.txt) · [Cockpit Tools Clean 发布页](https://github.com/brienzahartzler176-sudo/cockpit-tools-clean-share/releases/latest)

**先核对版本。** 此包只支持下方指定的桌面构建。已装其他版本时，请保留现有安装，按[社区汉化项目](https://github.com/yiheng8023/antigravity-chinese)查看适配情况，避免降级或强行覆盖。旧版 [2.34.0 部署说明](https://github.com/brienzahartzler176-sudo/cockpit-tools-clean-share/blob/clean-v1.4.2/docs/antigravity-setup.md) 仍可查阅。

<details>
<summary>Windows 详细命令和还原方法</summary>

### 下载并检测

在目标 Windows 用户的桌面会话里运行下面的 PowerShell。`Detect` 只读取安装位置、版本、汉化状态和窗口进程。

```powershell
$ErrorActionPreference = 'Stop'
$release = 'https://github.com/brienzahartzler176-sudo/cockpit-tools-clean-share/releases/download/clean-v1.7.2'
$setupDir = Join-Path $env:LOCALAPPDATA ('CockpitToolsClean\Setup-' + [guid]::NewGuid().ToString('N'))
New-Item -ItemType Directory -Path $setupDir -Force | Out-Null
$setupZip = Join-Path $setupDir 'Antigravity.Windows.Setup_1.1.0.zip'
$setupSums = Join-Path $setupDir 'ANTIGRAVITY-SETUP-SHA256.txt'
curl.exe -q --fail --location --silent --show-error --max-time 120 "$release/Antigravity.Windows.Setup_1.1.0.zip" --output $setupZip
if ($LASTEXITCODE -ne 0) { throw '部署包下载失败' }
curl.exe -q --fail --location --silent --show-error --max-time 120 "$release/ANTIGRAVITY-SETUP-SHA256.txt" --output $setupSums
if ($LASTEXITCODE -ne 0) { throw '校验文件下载失败' }
$setupHash = ((Get-Content -LiteralPath $setupSums -Raw).Trim() -split '\s+')[0]
if ($setupHash -ine '5e1e6d0014f4b7db33d5bf47985bd168a04d503bbdff5d6ac115a2ce597cbec9' -or (Get-FileHash -LiteralPath $setupZip).Hash -ine $setupHash) {
    throw '部署包 SHA-256 不匹配'
}
Expand-Archive -LiteralPath $setupZip -DestinationPath $setupDir
$deployScript = Join-Path $setupDir 'deploy-antigravity.ps1'
powershell.exe -NoProfile -File $deployScript -Action Detect
if ($LASTEXITCODE -ne 0) { throw '请先检查检测结果，再决定如何操作' }
```

如果只需查看电脑有没有反重力，到这一步即可。`Localized` 表示已识别到这份简体中文补丁，`Original` 表示检测到可汉化的官方原版。`Missing` 表示没找到桌面版。`idePaths` 列出发现的独立 IDE 路径。

### 安装、汉化与启动

在同一个 PowerShell 窗口继续。如果检测到原版正在运行，请先保存工作并从托盘退出。

```powershell
powershell.exe -NoProfile -File $deployScript -Action Deploy
if ($LASTEXITCODE -ne 0) { throw '请根据检测结果和 message 字段处理后重试' }
```

脚本只在缺少桌面版时下载官方 Windows x64 安装器，校验摘要及 Google LLC 签名后为当前用户安装。已装的匹配版本直接复用。部署包附带这版开源汉化的 MIT 源码。首次汉化会下载固定版本的便携 Node.js 和所需的打包工具，生成补丁并核对成品哈希，再替换应用资源。原始资源会留下备份。

执行成功时，部署结果显示 `status: Localized`、`version: 2.43.0` 和实际的 `path`，`windowPid` 对应打开的窗口。请在桌面确认出现中文欢迎页、菜单或设置页。Google 登录由使用者在官方页面完成。如果需要先安装汉化稍后再开，运行 `-Action Deploy -NoLaunch`。

| 检测结果 | 操作 |
| --- | --- |
| `MultipleInstallations` | 用 `-InstallPath '完整安装目录'` 选择目标，再运行检测和部署。 |
| `UnsupportedBuild`、`UnsupportedLayout` 或 `UnrecognizedResources` | 核对显示的路径和版本，使用对应版本的汉化说明。此部署包匹配桌面 2.43.0 的指定 x64 构建。 |
| 安装资源被占用 | 保存工作，从 Antigravity 托盘退出，再运行部署命令。 |
| 政策限制 PowerShell 脚本 | 先在本机磁盘解压并运行 `Get-ExecutionPolicy -List`。如果各作用域均未配置且默认策略是 Restricted，可用 `powershell.exe -NoProfile -ExecutionPolicy RemoteSigned -File $deployScript -Action Detect`，后续部署同样仅给当次进程设置 RemoteSigned。组织已配置策略时按本机策略运行。 |

恢复官方原始界面时，保存并退出 Antigravity，再运行 `powershell.exe -NoProfile -File $deployScript -Action Restore`。脚本核对本地备份后还原资源并打开窗口。Google 更新后可重新运行检测，按新版本的汉化适配结果操作。

[Google Antigravity 官方下载](https://antigravity.google/download) · [Windows 安装器记录](https://github.com/microsoft/winget-pkgs/blob/master/manifests/g/Google/Antigravity/2.43.0/Google.Antigravity.installer.yaml) · [简体中文 v3.3.77 源码与实测记录](https://github.com/yiheng8023/antigravity-chinese/releases/tag/v3.3.77) · [固定版本和校验值](../scripts/antigravity-deploy.json)

### 打开 Cockpit Tools Clean

已有 Cockpit Tools Clean 1.7.2 时打开它即可。首次使用时，如果别的 Cockpit Tools 正在运行，请先保存退出。在同一个 PowerShell 窗口继续下载、校验并启动纯净版。

```powershell
$cockpitZip = Join-Path $setupDir 'Cockpit.Tools.Clean_1.7.2_x64-portable.zip'
curl.exe -q --fail --location --silent --show-error --max-time 240 "$release/Cockpit.Tools.Clean_1.7.2_x64-portable.zip" --output $cockpitZip
if ($LASTEXITCODE -ne 0) { throw 'Cockpit Tools Clean 下载失败' }
$cockpitHash = '105da386004b0739f3cea6c860f85980c7265a475234eea8931833f67b972f0e'
if ((Get-FileHash -LiteralPath $cockpitZip).Hash -ine $cockpitHash) {
    throw 'Cockpit Tools Clean SHA-256 不匹配'
}
if (Get-Process -Name 'cockpit-tools' -ErrorAction SilentlyContinue) {
    throw '请先保存并退出正在运行的 Cockpit Tools'
}
Expand-Archive -LiteralPath $cockpitZip -DestinationPath $setupDir
$cockpitExe = Join-Path $setupDir 'Cockpit.Tools.Clean_1.7.2_x64-portable\cockpit-tools.exe'
Start-Process -FilePath $cockpitExe -WorkingDirectory (Split-Path -Parent $cockpitExe)
```

进入 **设置 → 关于**，核对 **Cockpit Tools Clean** 和 **v1.7.2**。便携版需要 Microsoft Edge WebView2 Runtime，可在系统缺少时从微软获取。[WebView2 Runtime 官方下载](https://developer.microsoft.com/microsoft-edge/webview2/#download-section)

</details>
