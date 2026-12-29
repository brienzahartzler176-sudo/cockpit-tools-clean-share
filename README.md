# Cockpit Tools Clean 1.7.2

**[下载 Windows x64 便携版](https://github.com/brienzahartzler176-sudo/cockpit-tools-clean-share/releases/download/clean-v1.7.2/Cockpit.Tools.Clean_1.7.2_x64-portable.zip)**　·　**[中文视频教程（1 分 33 秒）](https://github.com/brienzahartzler176-sudo/cockpit-tools-clean-share/releases/download/clean-v1.7.2/Cockpit.Tools.Clean_1.7.2_zh-CN.mp4)**　·　[反重力部署与汉化](docs/antigravity-setup.md)　·　[English](README.en.md)

Cockpit Tools Clean 是社区维护的无推广版。可以在一处查看多个 AI 编程工具的额度、管理自己的账号、启动 Antigravity（反重力）。看教程和下载都不用登录 GitHub。想收藏，登录后点右上角的 **Star**。

[![中文视频教程预览，点击下载带旁白和字幕的 MP4](docs/images/clean-172-guide.gif)](https://github.com/brienzahartzler176-sudo/cockpit-tools-clean-share/releases/download/clean-v1.7.2/Cockpit.Tools.Clean_1.7.2_zh-CN.mp4)

**视频章节**　00:04 交给 Agent　·　00:16 检查汉化　·　00:24 手动安装　·　00:50 首次启动　·　01:02 核对版本　·　01:09 切换布局　·　[字幕文件](https://github.com/brienzahartzler176-sudo/cockpit-tools-clean-share/releases/download/clean-v1.7.2/Cockpit.Tools.Clean_1.7.2_zh-CN.srt)

## 让 Agent 帮你装

把下面两行一起复制给能操作目标电脑的 Agent。它会先检查系统和已装版本，遇到不匹配的汉化包会保留原版。需要 Google 登录时，请自己在官方窗口完成。

```text
https://github.com/brienzahartzler176-sudo/cockpit-tools-clean-share
请按仓库里的部署教程，检查我的系统，装好并打开简体中文版反重力和无推广版 Cockpit Tools Clean。已装的能用就复用。
```

## 自己装 Windows 便携版

1. 下载上面的 **Windows x64 便携版**。在[发布页](https://github.com/brienzahartzler176-sudo/cockpit-tools-clean-share/releases/latest)手动选择时，找 `Cockpit.Tools.Clean_1.7.2_x64-portable.zip`。可用 [SHA256SUMS.txt](https://github.com/brienzahartzler176-sudo/cockpit-tools-clean-share/releases/download/clean-v1.7.2/SHA256SUMS.txt) 核对文件。
2. 已有旧版时先保存工作，从托盘退出旧程序。把新 ZIP **全部解压到新文件夹**，打开里面的 **`cockpit-tools.exe`**。请保留旁边的资源目录和命令行程序。需要 Windows 10/11 x64 和 [WebView2 Runtime](https://developer.microsoft.com/microsoft-edge/webview2/)。
3. 打开 **设置 → 关于**，确认是 **Cockpit Tools Clean 1.7.2**。在 **设置 → 外观 → 界面布局** 可切换经典版和新版。以后点「检查更新」会打开本仓库的发布页。

**反重力需单独安装。** 已有可用版本就直接打开。需要安装或汉化时，请看[分系统步骤和流程图](docs/antigravity-setup.md)。macOS、Linux 和 Windows ARM64 的反重力可从 [Google 官网](https://antigravity.google/download)下载。本页只提供 Windows x64 的 Clean 成品，其余平台可从源码构建。

## 这个版本改了什么

- 同步 [Cockpit Tools v1.7.2](https://github.com/jlcodes99/cockpit-tools/releases/tag/v1.7.2)。Codex 支持置顶账号，API 服务新增 ACP 会话管理。从 1.4.2 升级后可以继续用经典仪表盘，也可以选新版工作台，在「更多」中固定常用操作。
- 停用推广公告、赞助入口、推广预设和上游自动更新。普通供应商、自定义配置与本地数据目录沿用原有方式。[更新记录](CHANGELOG.zh-CN.md) · [改动和署名](NOTICE.md)
- 便携只指解压运行。数据默认仍在当前用户的 `~/.cockpit_tools`，可能和已安装的其他版本共用。Windows 启动时会注册 `cockpit-tools`、`cockpittools` 和 `zcode` 链接，同机安装其他版本时请留意链接由哪个程序打开。升级前请备份，勿把账号文件、配置、日志或备份发给别人。
- 本程序仍会因登录、配额查询、远程配置等功能联网。只使用获授权的账号，遵守各平台条款。

**仅限 macOS 源码版**。Gemini 桌面版的可选 OAuth 登录需要自己的 Google 桌面应用客户端配置。Windows 便携版无需设置。启动前在本机安全设置 `GEMINI_DESKTOP_OAUTH_CLIENT_ID` 和 `GEMINI_DESKTOP_OAUTH_CLIENT_SECRET`。授权范围还需得到 Google 许可。未配置时这项登录和刷新不可用，不影响反重力部署。请勿把凭据发到聊天或提交进仓库。

## 从源码构建

需要 [Tauri 2 构建依赖](https://v2.tauri.app/start/prerequisites/)、Node.js 24、Rust MSVC 和 Visual Studio C++ 工具。下面是 Windows x64 便携版的构建命令。建议用独立的构建输出目录。本次在 Windows 上构建时，为避免编译器崩溃，只对主程序包关闭了 Rust 代码优化。依赖库保留 release 优化。

```powershell
npm ci --ignore-scripts --no-audit --no-fund
npm run typecheck
node ./node_modules/tsx/dist/cli.mjs --test --test-concurrency=1 "src/**/*.test.ts" "tests/**/*.test.ts"
npm run test:release
node .\node_modules\vite\bin\vite.js build --target esnext --minify false
cargo build -j 5 --release --locked --package cockpit-cli --target x86_64-pc-windows-msvc
$env:CARGO_BUILD_JOBS = '3'
$env:RUST_MIN_STACK = '33554432'
npx tauri build --ci --no-bundle --target x86_64-pc-windows-msvc --config src-tauri/tauri.prebuilt-frontend.conf.json -- --locked --config profile.release.package.cockpit-tools.opt-level=0 --config profile.release.package.cockpit-tools.codegen-units=128
$target = if ($env:CARGO_TARGET_DIR) { $env:CARGO_TARGET_DIR } else { 'target' }
node scripts/release/build_windows_portable.cjs --app-config src-tauri/tauri.conf.json --release-dir "$target/x86_64-pc-windows-msvc/release" --output-dir "$target/portable" --version 1.7.2
Get-FileHash -Algorithm SHA256 "$target/portable/Cockpit.Tools.Clean_1.7.2_x64-portable.zip"
```

开发时可运行 `npm run tauri dev`。其他平台构建请先安装对应的 Tauri 依赖，再运行 `npm run tauri build`。本次只验证了 Windows x64。仓库中的 Homebrew Cask 指向上游原版，请勿用于安装 Clean。

[上游功能说明](https://github.com/jlcodes99/cockpit-tools/blob/v1.7.2/README.md) · [旧版功能说明和截图](https://github.com/brienzahartzler176-sudo/cockpit-tools-clean-share/blob/clean-v1.4.2/README.md#功能概览)

## 致谢

- Antigravity 账号切号逻辑参考：[Antigravity-Manager](https://github.com/lbjlaq/Antigravity-Manager)
- Codex API 服务集成 CLIProxyAPI，Codex Live WebRTC/sideband、Responses WebSocket 状态安全、canonical token accounting v2、Multi-Agent V2 兼容、Grok CLI 账号与 OAuth、Grok `apply_patch` 协议兼容，以及账号池错误分类与状态恢复边界参考其开源实现：[router-for-me/CLIProxyAPI](https://github.com/router-for-me/CLIProxyAPI)（MIT）
- Codex、Claude CLI 与 Claude Desktop Gateway 第三方供应商预设、模型映射，以及从会话 JSONL 汇总真实用量的方向参考：[CC Switch](https://github.com/farion1231/cc-switch)
- Claude 可选登录 helper 运行时基于：[Electron](https://github.com/electron/electron)
- Codex 账号代理使用 [Mihomo](https://github.com/MetaCubeX/mihomo) 独立进程处理受支持的 Clash 节点与分组，节点参数、嵌套分组与内置阻断策略的配置语义、本地连接日志接口以及健康检查与故障转移设计参考其官方源码和文档；内核由用户主动下载或导入，宿主安装包不内置，不代表官方合作关系。

感谢以上项目作者的开源贡献！如果这些项目对你有帮助，也请给他们点个 ⭐ Star 支持一下！

---

## 许可证

本项目默认采用 [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/deed.zh-hans) 许可协议（署名-非商业性使用-相同方式共享）。

- 允许：个人学习、研究、非商业场景下的使用与修改（需保留署名并遵循同协议分享要求）。
- 不允许：任何未获授权的商业使用（含企业内部商业目的、对外商业服务、付费产品集成、二次分发售卖等）。
- 商业授权：如需商业使用，请联系作者获取单独书面商业授权与报价。

---

## 免责声明

本项目仅供个人学习和研究使用。使用本项目即表示您同意：

- 未获得作者书面商业授权前，不将本项目用于任何商业用途
- 承担使用本项目的所有风险和责任
- 遵守相关服务条款和法律法规

项目作者对因使用本项目而产生的任何直接或间接损失不承担责任。
