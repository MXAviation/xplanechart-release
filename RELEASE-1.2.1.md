# XPlaneChart v1.2.1 — 全球机场适配 · 三语界面 · 插件直连 · 自动更新

> 仅供 X-Plane 12 飞行模拟参考，**不可用于真实飞行导航或任何实际航空运行**。

## 发布摘要

- **版本**：v1.2.1（Electron Universal：Intel x86_64 + Apple Silicon arm64）
- **安装包**：`XPlaneChart-1.2.1-universal.dmg`
- **SHA-256**：`4954233aeb67ae89daac29cf3ff77662a2b70f5ad4eacd62a23b3ed89689b8dc`
- **插件包**：`XPlaneChart-Plugin-1.0.0.zip`（XPlaneChart Bridge 1.0.0，Universal；解压后为 `XPlaneChart/mac_x64/XPlaneChart.xpl` 与 `XPlaneChart/VERSION`）
- **插件包 SHA-256**：`4375ce01097c4c3bb7f08e6ea6b2136a7ff671fd78d49982850c529526803fcb`
- **插件二进制 SHA-256**（`mac_x64/XPlaneChart.xpl`）：`cd5883fd52587c38ee3db63e89b215429aabf1030fd9dcf1769eff90b9fd041a`
- **用户手册（2026-12-18 修订，适用于 v1.2.1）**：
  - 中文：`User-Manual-CN.pdf`（SHA-256 `c4164df6322625c7b3214b5e71f70d225748aa4b94ee481d599e13aa3e5789ae`）
  - English：`User-Manual-EN.pdf`（SHA-256 `2a6f0834812504fd8fba54668f7031d57caaa95fc239c7b33cf9f88d72f52384`）
- **临时签名**：ad-hoc（`codesign --sign - --timestamp=none`）；不包含 Developer ID、团队标识、证书或个人机器信息，未做 Apple 公证。

## 1.2.1 新增功能完整清单

### 1. 中 / 英 / 日三语界面

- 界面支持 **简体中文（zh-CN）/ English（en）/ 日本語（ja-JP）**。
- 首次欢迎页与「设置 → 显示 → 界面语言」均可切换，选择持久化保存。
- 首次启动默认跟随系统语言；无法识别时回退到 English。
- 日期、时间、数字、经纬度按当前语言区域格式显示（如英文月份、日文年月日、千分位）。
- 机场列表的类型/海拔副标题、性能分级、地面数据状态、设置、更新状态、首次引导、使用说明均随语言切换。
- 机场专有名称保留原始数据，不做机器改写。

### 2. 全新首次使用欢迎页

- 欢迎页显示开发者 **KYO4926** 与个人网站 `kyo4926.fyi`。
- 欢迎页内置 **界面语言选择**，选好语言后无需重启即可进入本地化界面。
- 连接方式二选一：
  - **手动连接（详细教程）**：`Settings → Network → UDP PORTS`，`Port we receive on (legacy) = 49000`，勾选 `Accept incoming connections`，重启 X-Plane。
  - **插件模式（自动安装）**：软件自动探测 X-Plane 12 安装目录，把 XPlaneChart Bridge 插件安装到 `Resources/plugins/XPlaneChart/mac_x64/`；可选目录重试。
- 完成引导后写入 `setup-state.json`；后续启动、覆盖安装或升级到新版本均**不会重复弹出**。
- 已安装过旧版本的用户自动标记为已引导，升级不打扰。

### 3. XPlaneChart Bridge 插件（1.0.0）

- X-Plane 12 原生插件（C / XPLM SDK），通用二进制 `mac_x64/XPlaneChart.xpl`。
- 软件自动安装 / 修复插件；设置内可查看版本、路径、运行状态，无需手动复制文件。
- 插件读取 X-Plane 飞行 DataRef 并通过 **独立 UDP 端口 49010** 直接发送给应用：
  - 30+ 项飞行数据：位置、高度、气压高度、航向、姿态、空速、地速、升降速度、风速风向、重量、燃油、重心、发动机状态等。
  - 独立端口避开 X-Plane 自用的 49001，**无需修改 X-Plane 网络设置**。
  - 插件心跳 `XPCB` 仅用于识别插件存活，不伪造飞行数据；未进入飞行或未连接时应用保持「未连接」。
- 未检测到 X-Plane 目录时弹目录选择，不静默失败。
- 插件也单独打包为 `XPlaneChart-Plugin-1.0.0.zip` 供手动下载；内含 `XPlaneChart/VERSION` 与 `XPlaneChart/mac_x64/XPlaneChart.xpl`，解压到 `<X-Plane 12>/Resources/plugins/` 即可，或继续使用软件内一键安装。
- 插件源码与二进制均通过隐私检查：不含个人路径、用户名、设备名、邮箱、令牌或证书信息；仅链接 `XPLM.framework` 与 `libSystem.B.dylib`。

### 4. 全球机场适配（保持原有加载逻辑）

- 新增全球机场基础数据：
  - **48,083** 个机场（`airports-world.json`）
  - **15,587** 条跑道（`runways-world.json`）
  - **8,270** 个导航台（`navaids-world.json`）
- 保持原有加载链路：优先读取 `*-world.json`，缺失时回退到旧 `*-apac.json`；机场地面仍按本机 X-Plane `apt.dat` 全局索引按需解析。
- 机场列表分级加载、视野过滤、地面数据批量加载逻辑保持不变。

### 5. 设置内更新中心 + 启动自动更新

- 「设置 → 更新」新增：
  - 手动检查软件更新 / 从 GitHub 下载新版本 DMG。
  - 手动检查插件更新 / 更新插件。
  - **自动更新开关（默认开启）**。
- 自动更新逻辑：
  - 启动后自动检查 GitHub（之后每 6 小时检查一次）。
  - 应用有新版本时自动下载 DMG 到「下载」文件夹，并记录已下载版本避免重复下载。
  - 插件有新版本且 X-Plane 未运行时自动下载并安装；X-Plane 正在运行时提示退出后再更新，不强行替换。
  - 手动按钮仍可随时检查 / 下载 / 安装。
- GitHub API 限流或无配额时自动改用公开 Release Atom + 资产列表页，无需 Token；更新来源固定为 `MXAviation/xplanechart-release`。
- 自动更新状态会同步到设置面板，并通过 toast 通知用户。

### 6. 安装包与签名

- Universal Electron 应用（Intel + Apple Silicon），内置插件资源。
- 增加 Universal 合并规则，允许通用架构 `.xpl` 在 x64/arm64 构建间原样合并。
- 提供可复现的临时签名脚本 `tools/package-mac-adhoc.sh`：
  - `electron-builder --mac dir --universal`
  - `codesign --force --deep --sign - --timestamp=none`
  - 生成仅包含应用与 Applications 链接的 DMG，并对 DMG 做 ad-hoc 签名。
- 临时签名不关联 Apple 账号、团队 ID、证书或设备标识；正式分发仍建议使用 Developer ID 签名与公证。

### 7. 用户手册同步更新

- 中英文用户手册升级到 2026-12-18 修订版（适用版本 v1.2.1），封面与内容按 1.2.1 重写：
  - 新增「首次启动：欢迎页」：开发者、语言选择、手动 / 插件两种连接方式与不重复弹出说明。
  - 第 3 章新增「切换界面语言」「检查与安装更新」（自动检查、自动下载、插件自动更新、限流兜底）。
  - 第 4 章重写为「手动 UDP / 插件模式」双通道：对比表、插件安装与修复、状态判定、端口表（新增 49010 插件专用端口说明）。
  - 全球机场数据规模更新为 48,083 机场 / 15,587 跑道 / 8,270 导航台；FAQ、排障、附录 A 报文结构与术语表同步补充插件与三语说明。
- 手册同时更新到本地仓库、私有源码仓与公开下载仓对应文件。

## 实测验证记录

| 项目 | 结果 |
|---|---|
| 打包版从 DMG 副本启动 | 通过（ad-hoc 签名校验通过，界面正常显示） |
| 欢迎页 | 显示开发者、语言选择、手动 / 插件两种模式 |
| 三语界面 | 英文 / 日文主界面、设置面板、欢迎页均实测截图通过 |
| 插件加载 | X-Plane 12.4.4 日志 `XPluginStart` → `enabled` → `flight loop running` |
| 插件数据 | 真实飞行中收到 `XPCB 1.0.0` 与 `RREF`（lat 26.55463 / lon 106.80438 等） |
| 打包版插件连接 | 顶栏绿色「已连接 X-Plane」，实时显示姿态、位置、高度、速度等数据 |
| 升级不重复引导 | 模拟旧状态 `completed=true` 启动后直接进入主界面，不弹欢迎页 |
| 更新检查 | API 限流下 Atom 兜底返回成功：软件 1.2.1 已是最新（线上最新 1.2.0）；插件 1.0.0 暂无独立更新包 |
| UDP 协议单测 | `tools/test-udp.js`：5 通过 / 0 失败 |

## 安装与连接

1. 打开 DMG，将 `XPlaneChart.app` 拖入「Applications」。
2. 首次启动在欢迎页选择语言与连接方式：
   - 手动连接：按页面教程设置 X-Plane 的 Network 选项。
   - 插件模式：按提示自动安装插件并重启 X-Plane（也可手动解压 `XPlaneChart-Plugin-1.0.0.zip` 到 `<X-Plane 12>/Resources/plugins/`）。
3. 进入实际飞行后顶栏显示「已连接 X-Plane」即为正常。
4. 之后可在「设置」中查看插件状态、切换更新设置或手动检查更新。
5. 详细步骤见随附的中文 / 英文用户手册。

## English Summary

- Trilingual UI (简体中文 / English / 日本語) with locale-aware dates & numbers; language switch in onboarding and Settings.
- New first-run welcome wizard: developer info, language selection, manual connection tutorial, or one-click XPlaneChart Bridge plugin install.
- XPlaneChart Bridge 1.0.0: universal X-Plane 12 plugin, auto-installed, sends RREF flight data over dedicated UDP 49010 without X-Plane network setup.
- Global airport dataset: 48,083 airports, 15,587 runways, 8,270 navaids; original loading logic and APAC fallback preserved.
- Update center + automatic updates: startup checks (every 6 h), auto-download app DMG to Downloads, auto-install plugin updates when X-Plane is closed; API rate-limit safe (Atom fallback).
- Ad-hoc signed universal DMG; no personal certificate or machine binding.
- Plug-in packaged as `XPlaneChart-Plugin-1.0.0.zip` (privacy-scanned); updated CN/EN user manuals (2026-12-18) cover all v1.2.1 features.

## 日本語概要

- 表示言語を簡体中文 / English / 日本語に対応。日付・数値も地域形式で表示し、初回画面と設定から切替可能。
- 新しい初回ウェルカム画面：開発者情報、言語選択、手動接続チュートリアル、XPlaneChart Bridge プラグインの自動インストール。
- XPlaneChart Bridge 1.0.0：X-Plane 12 用ユニバーサルプラグイン。専用 UDP 49010 で飛行データを送信し、X-Plane のネットワーク設定は不要。
- 世界の空港データ対応：48,083 空港、15,587 滑走路、8,270 航法援助施設。既存の読み込みロジックと APAC フォールバックを維持。
- 起動時の自動更新確認（6 時間ごと）、アプリ DMG の自動ダウンロード、X-Plane 終了時のプラグイン自動更新、手動更新ボタン。
- ユニバーサル DMG は ad-hoc 署名済み。個人証明書や端末固有情報には関連付けられていません。
- プラグインは `XPlaneChart-Plugin-1.0.0.zip` として同梱・公開（プライバシー検査済み）。中国語・英語のユーザーマニュアルを v1.2.1 向けに改訂（2026-12-18）。
