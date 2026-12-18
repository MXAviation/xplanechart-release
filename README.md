# XPlaneChart

X-Plane 12 联动航图桌面应用（macOS Universal：Intel x86_64 + Apple Silicon arm64）。安装包、插件压缩包与用户手册均在 [Releases](../../releases) 页面。

- 最新版本：**v1.2.1**
- 界面语言：**简体中文 / English / 日本語**
- 连接方式：**手动 UDP** 或 **XPlaneChart Bridge 插件**（自动安装）
- 机场数据：全球 **48,083** 个机场、**15,587** 条跑道、**8,270** 个导航台
- 更新：启动时自动检查 GitHub（应用 DMG 自动下载、X-Plane 未运行时自动更新插件），设置内也保留手动检查
- 首次启动：欢迎页显示开发者、语言选择、手动连接教程 / 插件自动安装

## 下载

Release `v1.2.1` 提供：

- 软件：`XPlaneChart-1.2.1-universal.dmg`（本版本使用临时 ad-hoc 签名，不关联 Apple 账号、团队、证书或个人设备，未做 Apple 公证）
- 插件压缩包：`XPlaneChart-Plugin-1.0.0.zip`（与仓库内 `plugin/XPlaneChart-Plugin-1.0.0.zip` 相同；解压后把 `XPlaneChart` 文件夹复制到 `<X-Plane 12>/Resources/plugins/`，或直接使用软件欢迎页 / 设置中的自动安装）
- 用户手册（v1.2.1，2026-12-18 修订）：`User-Manual-CN-v1.2.1.pdf`、`User-Manual-EN-v1.2.1.pdf`
- 用户手册（旧版，2026-12-11 第二版，保留）：`User-Manual-CN.pdf`、`User-Manual-EN.pdf`

**安装**：打开 DMG，将 `XPlaneChart.app` 拖入「Applications」；首次启动按欢迎页选择界面语言与连接方式。

> 仅供 X-Plane 12 飞行模拟参考，**不可用于真实飞行导航或任何实际航空运行**。
>
> 源码与构建脚本位于私密仓库 `MXAviation/XPlaneChart`（tag `v1.2.1`）。
