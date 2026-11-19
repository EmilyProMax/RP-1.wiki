**[English](RO-&-RP-1-Advanced-Install-for-1.10.1)** ｜ **中文** ｜ [中文目录](zh-index)

> [!WARNING]
> 本安装指南已过时，不适用于当前版本的 KSP。请改阅 https://github.com/KSP-RO/RP-1/wiki/Installation 。

欢迎阅读 KSP 1.10.1 上 RSS、RO 与 RP-1 的高级安装指南。

RSS/RO/RP-1 复杂且脆弱。__请仔细阅读并遵循这份详细指南的每一个字。__ 如果你想要一份速查指南，请移步[此处](https://github.com/KSP-RO/RP-0/wiki/RO-&-RP-1-Installation-for-1.10.1)。

不严格照本指南执行会搞坏东西，并让你非常抓狂。遵循本指南同样是申请支持的前提条件。

### 目录

**免责声明：[已知问题](#免责声明已知问题)**

**1. 主安装说明**

* [准备全新安装](#preparing-for-Installation)
* [主安装](#主安装)

**2. [可选的视觉与音效 Mod](#optional-visual--sound-mods)**

**3. [后续步骤](#3后续步骤)**

**4. 可选说明**
* [隐藏未配置的部件](#隐藏未配置的部件)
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

## §1：主安装说明

_注：本指南针对 **KSP 1.10.1**。如果你想在其他版本上安装，需要参考另一份指南。_

### 准备安装

1. 安装一份全新的 KSP 1.10.1。不要试图在你原有的、已装 Mod 的 KSP 之上安装。
    * **注意**：如果这份副本由 Steam 管理，请重命名或移动游戏目录（位于 `Steam/steamapps/common/`），这样 Steam 就找不到你装了 Mod 的安装，也无法覆盖或改动它。
    * 如果你当前的 KSP 还不是 1.10.1，可以在 Steam 中降级：在 Steam 库中打开 KSP 的「属性」，进入「Betas」标签页，在下拉菜单中选择 1.10.1。
2. 安装 [CKAN](https://github.com/KSP-CKAN/CKAN/releases)，并让它指向你全新的 KSP 1.10.1 安装。
    * 如果你不知道如何安装或使用 CKAN，请阅读 [CKAN 101](CKAN-101-zh)。
    * **注意**：CKAN 不会覆盖你手动安装或修改过的 Mod 文件夹。除非你已清楚自己在做什么，否则请确保 `GameData` 文件夹中**只**包含 `Squad` 文件夹。
    * 点击左上角的「设置」，点击「Compatible KSP versions」。确保勾选 1.8 与 1.9 版本，而**不要**勾选其他任何版本。
    * 添加 Mechjeb-dev 仓库：
    1. 打开 CKAN，进入 Settings → CKAN Settings。
    2. 找到 Metadata Repositories 列表，点击 New。
    3. 选择名为 `MechJeb2-dev` 的那一项，确认它已加入列表。

### 主安装
_注：在选择安装某个建议的 Mod 时请留心。先了解它是做什么的，以及你是否想要这些功能。大多数 Mod 都有论坛页面，其中包含对其功能的简要说明。_

3. 通过 CKAN，如果你只想玩沙盒，选择 **Realism Overhaul**；如果你想玩生涯或沙盒，选择 **Realistic Progression One**。
4. 点击绿色的「Apply changes」按钮，开始安装所选 Mod 及其依赖项。
**不要**让 CKAN 安装任何「Suggestion」（建议项），但「Recommendation」（推荐项）确实是推荐的，除非你知道自己在做什么，否则应当安装。请注意，部分推荐 Mod 需要从两个选项中做出选择：

    * 默认会选中 `MechJeb 2 2.11.0.0`。取消勾选它，改为选择其正下方的 `MechJeb 2 - DEV RELEASE`，以获得最新的 MJ 更新。

    * 安装 RealAntennas 时，会提示你选择 KSPBurst 的版本——完整版（即 KSPBurst）或 KSPBurst lite。**请选择完整版**，它能大幅提升性能。

    * Ven's Stock Revamp __或__ ReStock：这两个 Mod 都会改变原版部件的模型。这基本取决于个人偏好。只是不要两个都装，并确保不要移除 Ven's Core 和 Ven's New Parts。

    * TestFlight __或__ TestLite：两者以略有不同的方式实现发动机故障与额定燃烧时间。TestFlight 的更新更近，并且某些新的 RO 功能需要它，但 TestLite 也仍然是不错的选择。

    * RCS Build Aid __或__ RCS Build Aid Continued：两者应该都可以，抛硬币决定吧。原版最近重新开始维护，现在可能（也可能不）比它的衍生版更先进

5. 通过 CKAN，按你想要游玩的分辨率选择**一个**「Real Solar System Textures」。分辨率越高画面越好，但会牺牲性能，并对内存/显卡有更高要求。

6. 启动 KSP 验证游戏能正常运行。新建一个沙盒或生涯模式存档，确认没有明显异常或爆炸。

7. _可选_：安装 Principia。下载链接见本 README 顶部的链接：https://github.com/mockingbirdnest/Principia/blob/master/README.md
    * **警告：** Principia 是对 KSP 的彻底改造，从根本上改变了游戏的运作方式。它可能引发一些 bug，而且即便它运行完美，也会让学习 RP-1 机制变得更加困难。如果你既没玩过 RP-1 也没玩过 Principia，安装前请三思。

    * _Principia 是什么，为什么我要在意？_ 如果你是硬核的轨道力学爱好者，并且一直抱怨 KSP 没有正确模拟轨道摄动与拉格朗日点，那么 Principia 就是为你准备的。如果你刚接触 RP-1，或者正挠着头问「拉格朗日点是什么？」，那你大概应该先跳过 Principia，专注于掌握游戏的其他机制。月球周围只有少数轨道是稳定的，在月球周围搭建通信网络也只能维持几个月。更多信息请阅读[这篇概述（侧边栏也有链接）](https://github.com/mockingbirdnest/Principia/wiki/Concepts)。

    * __注意__：Principia 与 Persistent Rotation 冲突，因为 Principia 提供并实现了时间加速期间更真实的旋转模型。

### 可选的视觉与音效 Mod

* RSSVE 大幅改善太阳系的视觉效果，强烈推荐。请根据你的内存与 CPU/GPU 性能选择低分辨率或高分辨率版本。
* RSS-CanaveralHD 为你提供高分辨率的卡纳维拉尔角 / 肯尼迪航天中心地形。你还可以安装 CanaveralPads，在卡纳维拉尔角沿岸增加更多发射场。**如果你想从卡纳维拉尔角以外的发射场起飞，这些对你毫无用处，因此非常可选。**
* Distant Object Enhancement 改善飞行中远处行星与飞行器的视觉效果。
* PlanetShine 添加来自行星反照率的反射光。
* TUFX 为 KSP 画面添加后期处理。
    * 另见：[TUFX 设置调整](https://github.com/KSP-RO/RP-0/wiki/New-FAQs#i-cant-see-any-continents-in-map-view-or-the-continents-are-really-hard-to-see)
* RSS Correct Ultra High Resolution Unique Galaxy Background CubeMap：从[天空盒 KSP 论坛链接](https://forum.kerbalspaceprogram.com/index.php?/topic/166476-rss-correct-ultra-high-resolution-unique-galaxy-background-cubemap/)获取 RSS 最佳、最真实的天空盒
用你偏好的贴图替换方式加载（已在 1.8 - 1.10 上通过 CKAN 安装 TextureReplacer 测试过）
* AudioMuffler v2.6.1，发布页：https://github.com/SerTheGreat/Audio-Muffler-Redux/releases

## §3：后续步骤
恭喜，你已完成。接下来你应该做这些：

1. 可以考虑尝试下面的一些可选安装步骤。
2. 也许还可以从我们的[推荐额外 Mod 列表](Recommended-Extra-Mods-zh)中安装更多 Mod。注意该页面混有不同 KSP 版本的内容，其中一些信息可能不如本页新。如果两者相互矛盾，请以**本**页为准。
3. 如果你在玩 RP-1，请继续进行[新生涯设置](New-Career-Settings-zh)。
4. 不妨读读关于你的新安装的[一些思考](Proper-Care-and-Feeding-of-Your-Install-zh)。
5. 最后，向上滚动并找到 wiki 侧边栏。「**入门**（Getting Started）」一节包含大量帮助与指导信息。
6. 如果你是第一次玩 RP-1，请阅读[教程](https://github.com/KSP-RO/RP-0/wiki/First-Rocket-&-Early-Career-Tutorial)与[常见问题](https://github.com/KSP-RO/RP-0/wiki/New-FAQs)。

## §4：可选说明

### 隐藏未配置的部件
如果你想整理载具组装楼（VAB）中的部件列表，可在 `GameData` 文件夹中创建名为 `NoNonRO` 和 `NoNonRP0` 的空文件夹，以隐藏未针对 RO 与 RP1 正确配置的部件。如果你已经启动过 KSP（为了验证安装，你本该已经启动过），请删除 GameData 中的 ModuleManager.ConfigCache，以强制 ModuleManager 重新生成配置。
