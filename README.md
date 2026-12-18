# XPlaneChart

X-Plane 12 联动航图桌面应用（macOS Universal：Intel x86_64 + Apple Silicon arm64）。安装包在本仓库 [Releases](../../releases) 页面。

- 最新版本：**v1.2.1**
- 界面语言：**简体中文 / English / 日本語**
- 连接方式：**手动 UDP** 或 **XPlaneChart Bridge 插件**（自动安装）
- 机场数据：全球 **48,083** 个机场、**15,587** 条跑道、**8,270** 个导航台
- 更新：设置内手动检查，启动时自动检查 GitHub（应用 DMG 自动下载、X-Plane 未运行时自动更新插件）
- 首次启动：欢迎页显示开发者、语言选择、手动连接教程 / 插件自动安装

## 下载与安装

1. 打开 [Releases](../../releases)，下载 `XPlaneChart-1.2.1-universal.dmg`。
2. 将 `XPlaneChart.app` 拖入「Applications」。
3. 首次启动按欢迎页选择语言与连接方式。

- 本版本使用临时 ad-hoc 签名（不关联 Apple 账号、团队、证书或个人设备），未做 Apple 公证。
- 仅供 X-Plane 12 飞行模拟参考，**不可用于真实飞行导航或任何实际航空运行**。

### 插件包（可选）

插件模式会自动安装 XPlaneChart Bridge，无需手动下载。也可以单独下载插件压缩包：

- Release 资产或 `plugin/XPlaneChart-Plugin-1.0.0.zip`（Universal，含 `XPlaneChart/VERSION` 与 `XPlaneChart/mac_x64/XPlaneChart.xpl`）。
- 手动安装：解压后把 `XPlaneChart` 文件夹复制到 `<X-Plane 12>/Resources/plugins/`，然后启动 X-Plane 12。

## 文档

- [v1.2.1 更新说明 / Release Notes](RELEASE-1.2.1.md)
- 用户手册（CN，2026-12-18 修订，适用 v1.2.1）：`docs/User-Manual-CN.pdf`
- User Manual (EN, revised 2026-12-18 for v1.2.1): `docs/User-Manual-EN.pdf`

> 源码仓库为私密：`MXAviation/XPlaneChart`（tag `v1.2.1`）
