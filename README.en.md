# Cockpit Tools Clean 1.7.2

[Windows x64 portable ZIP](https://github.com/brienzahartzler176-sudo/cockpit-tools-clean-share/releases/download/clean-v1.7.2/Cockpit.Tools.Clean_1.7.2_x64-portable.zip) · [Chinese video tutorial](https://github.com/brienzahartzler176-sudo/cockpit-tools-clean-share/releases/download/clean-v1.7.2/Cockpit.Tools.Clean_1.7.2_zh-CN.mp4) · [Release notes](CHANGELOG.md) · [简体中文](README.md)

This noncommercial community build of [Cockpit Tools v1.7.2](https://github.com/jlcodes99/cockpit-tools/tree/v1.7.2) disables upstream promotions and the automatic installer. [Attribution and changes](NOTICE.md)

## Windows 10 and 11 on x64

1. Download the portable ZIP above. Verify the file against [SHA256SUMS.txt](https://github.com/brienzahartzler176-sudo/cockpit-tools-clean-share/releases/download/clean-v1.7.2/SHA256SUMS.txt).
2. Save your work and quit any older copy from the tray. Extract the entire ZIP to a fresh directory. Keep the bundled CLI and resources beside `cockpit-tools.exe`, then open that executable. The app requires [Microsoft Edge WebView2](https://developer.microsoft.com/microsoft-edge/webview2/).
3. Check **Settings → About** for **Cockpit Tools Clean 1.7.2**. Switch between the classic dashboard and the new workspace under **Settings → Appearance**. Use **Check for updates** to open [Clean releases](https://github.com/brienzahartzler176-sudo/cockpit-tools-clean-share/releases/latest).

The app stores accounts and settings in the current user's profile, normally `~/.cockpit_tools`. Other installations may use the same data. Back it up privately before upgrading. Never share account files, private backups or logs. Authentication, quota checks and remote configuration can still use the network. Use only accounts you are authorized to access.

Only macOS builds include the Gemini desktop OAuth integration. The optional flow and token refresh require a locally configured, authorized Google desktop client. Set `GEMINI_DESKTOP_OAUTH_CLIENT_ID` and `GEMINI_DESKTOP_OAUTH_CLIENT_SECRET` securely before starting the app. Do not commit these values. Antigravity setup is independent.

## Antigravity and other platforms

Antigravity is a separate app. Get the build for your OS and CPU from [Google](https://antigravity.google/download). The [Simplified Chinese deployment guide](docs/antigravity-setup.md) explains version detection, compatible localization and restoration. Complete Google sign-in yourself on the official page.

For the Windows build commands see the [build section](README.md#从源码构建). Other platforms require [Tauri 2 prerequisites](https://v2.tauri.app/start/prerequisites/) and a source build. Only the Windows x64 package was verified for this release. The upstream Homebrew cask installs the original edition.

## Acknowledgments

- Antigravity account switching logic references: [Antigravity-Manager](https://github.com/lbjlaq/Antigravity-Manager)
- The Codex API service integrates CLIProxyAPI. Codex Live WebRTC/sideband support, Responses WebSocket state safety, canonical token accounting v2, Multi-Agent V2 compatibility, Grok CLI accounts and OAuth, Grok `apply_patch` protocol compatibility, and account-pool error classification and recovery boundaries reference its open-source implementation: [router-for-me/CLIProxyAPI](https://github.com/router-for-me/CLIProxyAPI) (MIT)
- Third-party provider presets and model mapping for Codex, Claude CLI, and Claude Desktop Gateway, along with the approach to aggregating actual usage from session JSONL files, reference: [CC Switch](https://github.com/farion1231/cc-switch)
- The optional Claude sign-in helper runtime is based on: [Electron](https://github.com/electron/electron)
- Codex account proxies use [Mihomo](https://github.com/MetaCubeX/mihomo) as a separate process for supported Clash nodes and groups. Configuration semantics for node options, nested groups, and built-in blocking policies, local connection-log APIs, health checks, and failover design reference its official source and documentation. Users explicitly download or import the engine; the host installer does not bundle it. This does not imply an official partnership.

Thanks to the authors of these projects for their open-source contributions! If these projects have helped you, please give them a ⭐ Star to show your support!
---

## License

This project is licensed under [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/).

- Allowed: personal learning, research, and non-commercial use/modification (with attribution and share-alike obligations).
- Not allowed: any commercial use without authorization (including internal commercial operations, external paid services, paid product integration, or resale/redistribution for profit).
- Commercial license: contact the author for a separate written commercial license and pricing.

---

## Disclaimer

This project is for personal learning and research purposes only. By using this project, you agree to:

- Not use this project for any commercial purposes without prior written authorization from the author
- Bear all risks and responsibilities of using this project
- Comply with relevant terms of service and laws and regulations

The project author is not responsible for any direct or indirect losses arising from the use of this project.
