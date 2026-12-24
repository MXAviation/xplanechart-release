# AVIOR（XPlaneChart）

X-Plane 12 专业航图、飞行准备与滑行引导桌面应用，品牌名 **AVIOR**。macOS Universal（Intel x86_64 + Apple Silicon arm64）。安装包、游戏内插件包与最新版英文 / 日文 / 中文用户手册（PDF）均在 [Releases](https://github.com/MXAviation/xplanechart-release/releases/latest) 页面下载；仓库文件区只保留最新版本的手册 PDF 与全部版本插件包，全部历史安装包按版本存放在各自的 Release 页面。

- 最新版本：**v1.3.1**（配套 XPlaneChart Bridge 插件 **v1.1.1**）
- 界面语言：**全英文（English-only）**，按 Apple Human Interface Guidelines 设计的 macOS 原生深色工作区
- 机场数据：全球 **48,083** 个机场、**15,587** 条跑道、**8,270** 个导航台；地面滑行道与机位读取本机 `apt.dat` 离线绘制
- 连接方式：手动 UDP 或 **XPlaneChart Bridge 插件**（插件通信使用本机端口 49180 / 49181）
- 用户手册：English / 日本語 / 简体中文，提供 **PDF**

## v1.3.1 本版更新要点

- **主页面 Apple HIG 全面重做**：中性石墨材质、SF 系统字体、单一 AVIOR 蓝强调色；左侧栏重组为 Overview / Flight Prep / Ground / Data，顶部工具栏收敛为搜索、连接状态、Map、Settings、Guide Sync、Auto Route、Taxi Guidance 与 More（…）菜单；Inspector、全宽工作区、浮层控件、地图弹出面板与对话框全部统一。支持键盘焦点、Reduce Motion / Reduce Transparency / Increase Contrast。1024 px 最小宽度无横向溢出。
- **新 Logo**：四叶 X 螺旋桨图标（四片镜像对称刻面桨叶、中心桨毂与精密环、深蓝圆角底）+ **手工几何矢量的 AVIOR 五字母字标**（非现成字体：大写字高 28u、主笔画约 6.2u、45° 切角、字距 8.6–9.2u）。左上角只保留图标 + 大字。
- **三语手册专业排版**：新增日文手册；英文、日文、中文全部重排——品牌封面、藏青章节标题与分隔线、提示框、隔行表头表格与多语言字体；公开下载页提供三种语言 PDF。
- **专业地面图与引导**：滑行道按 `apt.dat` 全部真实中心线绘制（含浦东 T2 全部线路与 `ltype 1/10/7/11`），蓝线严格沿同一中心线图计算，终点不拉直；机位带分类圆徽、双环、完整编号、参考引入线与不阻挡缩放的悬停卡；主图与 Guide Window 使用标准免费白飞机剪影（Material `flight`，Apache-2.0），尺寸克制；Guide Window 以大字显示方向与转向距离，并配大比例尺追随机场图。机内面板与 HUD 仅英文文字 + 方向图标。
- **实数据计算**：客舱／重心、起飞着陆性能与续航由真实 `.acf` 参数与实时 DataRef 计算，不写死机型预设或编造默认值；核心路由与图表 6 个模块以 AES-256-GCM 加密打包。
- **地形与地图**：Terrarium DEM 山体阴影与等高线、光标海拔、旋转罗盘；机场放大时自动隐藏次要道路名与村镇标签。

## 下载与 SHA-256 校验（Release `v1.3.1`）

| 文件 | 大小 | SHA-256 |
| --- | --- | --- |
| `AVIOR-1.3.1-universal.dmg` | 202,328,981 B | `388c63abc60499df844cea4b56e8f5e8172f73c93dc29b84f4839de860c9654d` |
| `XPlaneChart-Plugin-1.1.1.zip` | 62,820 B | `6b1a781eb470a22ca6d533872d434182ea33d464b148b175d9f237cb933d8f43` |
| `User-Manual-EN.pdf` | 154,629 B | `a97dca95309f1f0d829c538929c0e66706a318b23c939414c8fbc3d6ec4fc019` |
| `User-Manual-JA.pdf` | 141,465 B | `dd4ce181ae6db74b94cf8416e0d6bcaa9ad362ace238ea2f3dcc69526746e698` |
| `User-Manual-CN.pdf` | 545,045 B | `3fd7e49be9994040847e18bc408fd0634d86a29dbaf219808ef4549a764a6a95` |

## 全部历史版本下载

安装包与插件按版本放在各自的 Release 页面；**本仓库文件区只保留最新版本（v1.3.1）的手册 PDF 与插件包**。

| 版本 | 安装包 | 插件 | 手册 |
| --- | --- | --- | --- |
| v1.3.1（最新） | `AVIOR-1.3.1-universal.dmg` | `XPlaneChart-Plugin-1.1.1.zip` | EN / JA / CN PDF（本仓库文件区） |
| v1.3.0 | `AVIOR-1.3.0-universal.dmg` | `XPlaneChart-Plugin-1.1.0.zip` | — |
| v1.2.3 | `XPlaneChart-1.2.3-universal.dmg` | `XPlaneChart-Plugin-1.0.0.zip` | — |
| v1.2.2 | `XPlaneChart-1.2.2-universal.dmg` | `XPlaneChart-Plugin-1.0.0.zip` | — |
| v1.2.1 | `XPlaneChart-1.2.1-universal.dmg` | `XPlaneChart-Plugin-1.0.0.zip` | — |
| v1.2.0 | `XPlaneChart-1.2.0-universal.dmg` | — | — |
| v1.1.1 | `XPlaneChart-1.1.1-universal.dmg` | — | — |
| v1.1.0 | `XPlaneChart-1.1.0-universal.dmg` | — | — |
| v1.0.1 | `XPlaneChart-1.0.1-arm64.dmg` | — | — |
| v1.0.0 | `XPlaneChart-1.0.0-arm64.dmg` | — | — |
| swift-v1.2.0 | `XPlaneChart-Swift-1.2.0.dmg` | — | — |

> 全部历史版本手册（PDF 与可编辑 Word）保存在私有源码仓 `MXAviation/XPlaneChart` 的 `docs/manuals/` 目录及其各版本 Release，不在本公开下载仓内。

## 安装与使用

1. **桌面 App**：下载 DMG，将 `AVIOR.app` 拖入「应用程序」。临时 ad-hoc 签名首次如提示无法验证开发者，请右键选择「打开」，或执行 `sudo xattr -cr /Applications/AVIOR.app`。
2. **游戏内插件**：退出 X-Plane（Steam 版请保持 Steam 客户端运行），解压插件 zip，将 `XPlaneChart` 文件夹放入 `<X-Plane 12>/Resources/plugins/`，再通过 Steam 启动 X-Plane。更新已有插件后须完全重启 X-Plane。游戏内入口：`Plugins → XPlaneChart Bridge Panel`。
3. **手册**：下载上述 PDF（English / 日本語 / 简体中文）；PDF 封面、目录、表格与多语言字体已逐页检查。

> 本软件及全部数据仅供模拟飞行与爱好者制图参考，不可用于真实飞行导航或任何实际航空运行。
