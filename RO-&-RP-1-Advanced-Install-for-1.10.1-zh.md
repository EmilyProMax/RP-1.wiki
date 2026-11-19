**[English](RO-&-RP-1-Advanced-Install-for-1.10.1)** ｜ **中文** ｜ [中文目录](zh-index)

> [!WARNING]
> 本安装指南已过时，不适用于当前版本的 KSP。请改阅 https://github.com/KSP-RO/RP-1/wiki/Installation 。

欢迎阅读 KSP 1.10.1 上 RSS、RO 与 RP-1 的高级安装指南。

RSS/RO/RP-1 复杂且脆弱。__请仔细阅读并遵循这份详细指南的每一个字。__ 如果你想要一份速查指南，请移步[此处](https://github.com/KSP-RO/RP-0/wiki/RO-&-RP-1-Installation-for-1.10.1)。

不严格照本指南执行会搞坏东西，并让你非常抓狂。遵循本指南同样是申请支持的前提条件。

### 目录

**免责声明：[已知问题](#disclaimer-known-issues)**

**1. 主安装说明**

* [准备全新安装](#preparing-for-Installation)
* [主安装](#main-installation)

**2. [可选的视觉与音效 Mod](#optional-visual--sound-mods)**

**3. [后续步骤](#3-next-steps)**

**4. 可选说明**
* [隐藏未配置的部件](#hide-unconfigured-parts)
* [获取最新的 Realism Overhaul](#get-the-latest-realism-overhaul)

## 免责声明：已知问题
_注：这些是你严格照本指南操作时会遇到的问题。它们基本无害。_

* EVE 不会在主菜单所显示的地球上空加载云层。这是正常且预期之内的现象。
* 如果游戏在加载主菜单之前卡死，请给它一些时间。若持续超过几分钟，直接关闭并重新启动即可。
* 使用 SCANsat v20+ 会造成极端的内存占用，常常超过 32 GB。解决方法是在 SCANSat/PluginData/Settings.cfg 中把 "VisibleMapsActive = False"。
* 如果你的安装位于 Linux 上，必须从本地游戏目录启动游戏，否则游戏会加载错误的物理文件（导致程序化机翼在发射台上过热以及其他问题）
* ROTanks 的 Toroidal 与 Radial 贮箱存在一些[贴图问题](https://github.com/KSP-RO/ROTanks/issues/43)。
* Persistent Thrust 这个 Mod 可能导致某些发动机完全不产生推力。请避免使用。
* KER 可能导致飞行场景随机崩溃。这通常伴随 `RCS exceeded loop count` 的日志刷屏。
