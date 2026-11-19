**[English](RO-&-RP-1-Installation-for-1.8.1)** ｜ **中文** ｜ [中文目录](zh-index)

> [!WARNING]
> 本安装指南已过时，不适用于当前版本的 KSP。请改为参阅 https://github.com/KSP-RO/RP-1/wiki/Installation。

欢迎阅读在 KSP 1.8.1 上安装 RSS、RO 与 RP-1 的说明。

RSS/RO/RP-1 复杂且脆弱。__请仔细阅读并遵循本详细指南的每一个字。__

不严格照本指南执行会弄坏东西，让你非常沮丧。与以往的指南不同，这是一份完整的安装指南，不仅安装核心 RO/RP-1，还安装与其配合使用的必需附加 Mod。因此它很 _长_。不要被长度吓到；多出来的文字是为了更好地手把手带你走完整个过程。

本指南也有[视频版，感谢 Carnasa。](https://www.youtube.com/watch?v=6glycvICehU)

![](https://imgur.com/8sStQE5.png)

### 目录

**免责声明：[已知问题](#0-known-issues)**

**1. 主要安装说明**

* [准备新安装](#preparing-for-Installation)
* [主要安装](#主要安装)
* [更新损坏的 Mod](#updating-broken-mods)

**2. 附加 Mod 安装**
* [必需的附加 Mod](#必需的附加-mod)
* [可选的视觉与音效 Mod](#optional-visual--sound-mods)

**3. [后续步骤](#3后续步骤)**

**4. 可选说明**
* [隐藏未配置的部件](#隐藏未配置的部件)
* [获取最新的 Realism Overhaul](#获取最新的-realism-overhaul)

## 免责声明：已知问题
_注意：以下是 Neph 边回忆边整理的不完整列表。这些就是你在严格照本指南操作时会遇到的问题。它们大多无害。_

* ~~在编辑器侧边栏中，程序化贮箱显示为黑色。~~（随着 Texture Unlimited 1.5.10.25 版本的发布，这已不再是问题。不过该版本的 Texture Unlimited 需要在 CKAN 中显式选择，因为它被官方指定为仅适用于 1.8 之后的版本。但实际上它在 KSP 1.8.1 上也能用）
* ROTanks 在编辑器侧边栏中缺少顶部。
* ~~即使你安装了正确版本的 RSSVE，AVC 也会提示它与你的 KSP 和 Unity 版本不兼容。~~（随着 1.8 版 RSSVE 的最新发布，这已不再是问题。）
* Scatterer 不会在主菜单中显示地球上的云层。这是正常且符合预期的。
* Kerbal Joint Reinforcement 的「完全刚性连接」（perfectly rigid clamps）选项可能导致火箭晃动。
* ~~Principia 与较新的空射（airlaunch）功能配合不佳。如果你打算大量试飞 X 型飞机，可能想把 Principia 从安装中排除。~~
* 如果你的游戏在加载主菜单前卡死，直接关闭它再重新启动即可。
* 使用 SCANsat v20+ 会导致内存占用极高，常常超过 32 GB。可以通过打开 SCANSat/PluginData/Settings.cfg，并把 "VisibleMapsActive = False" 来解决
* 如果你使用的是 Linux 安装，必须从本地游戏目录启动游戏，否则游戏会加载错误的物理文件（导致程序化机翼在发射台上过热以及其他问题）

## §1：主要安装说明

_注意：本指南针对 **KSP 1.8.1**。如果你想在其他版本上安装，需要另一份指南。_

### 准备安装

1. 安装一份全新的 KSP 1.8.1。不要尝试在旧的已装 Mod 的 KSP 上覆盖安装。
    * **注意**：如果这是 Steam 控制的副本，请重命名或移动游戏目录（位于 `Steam/steamapps/common/`），以免 Steam 找到你装过 Mod 的安装并试图覆盖或改动它。
2. ~~删除 `Ships` 文件夹及其子目录中的所有 _文件_（包括 `@thumbs` 里的那些），但保留 _文件夹_。~~（当前版本的 CKAN 已不再需要这样做。在安装 FAR 时，它会询问你是否要覆盖飞船文件）
3. 安装 [CKAN](https://github.com/KSP-CKAN/CKAN/releases)，并将其指向你新建的 KSP 1.8.1 安装。
    * 进入左上角的 Settings，点击 "Compatible KSP versions"。确保**只**保留 1.8 版本的勾选。
    * 如果你不知道如何安装或使用 CKAN，请阅读 [CKAN 101](CKAN-101-zh)。
    * **注意**：CKAN 不会覆盖你手动安装/修改过的 Mod 文件夹。除非你已经清楚自己在做什么，否则请确保你的 `GameData` 文件夹中**只**包含 `Squad` 文件夹。

### 主要安装
_注意：在选择安装推荐（recommended）或建议（suggested）的 Mod 时要留心。先了解它是做什么的、你是否想要那些功能。大多数 Mod 都有论坛页面，其中包含对其功能的简短说明。_

4. 通过 CKAN 选择 "Real Solar System"
5. 通过 CKAN 选择**一个**你想要的分辨率的 "Real Solar System Textures"。分辨率越高看起来越好，但代价是性能以及更高的内存/显卡要求。
6. 通过 CKAN 选择 Realism Overhaul
7. （**RP-1 玩家**）通过 CKAN 选择 Realistic Progression One。
8. （**可选**）如果你不玩 RP-1，但想要更真实的再入加热，通过 CKAN 选择 Deadly Reentry。
9. 点击绿色的 "Apply changes" 按钮，开始安装所选 Mod 及其依赖。**不要**让 CKAN 安装任何 "Recommendations" 或 "Suggestions"。
10. 启动 KSP 验证游戏能正常运行。进入一个新的沙盒或生涯模式，看看有没有明显不对或爆炸的东西。

## §2：附加 Mod 安装
只有 RO/RP-1 永远不够。你大概还想要更多 Mod。本节包含对最必需的一些 Mod 的详细安装说明。

其中一些 Mod 可能只针对较旧的 KSP 版本，但仍然可用。为了确保你能在 CKAN 中看到它们，请告诉 CKAN 允许兼容 KSP 版本 1.8、1.7 和 1.6。

### 必需的附加 Mod
1. 打开 CKAN，进入 Settings → CKAN Settings。
2. 找到 Metadata Repositories 列表，点击 New。
3. 选择名为 `MechJeb2-dev` 的那一项，确认它已加入列表。
4. 关闭设置，点击刷新按钮。
5. 选择以下 Mod：
    * B9 Aerospace Procedural Wings (Fork)
    * Hangar Extender
    * KRASH
    * Kerbal Engineer Redux
    * Kerbalism - RealismOverhaul Config
    * KSP Wheel
    * Mechjeb 2 - DEV RELEASE  ( https://github.com/MuMech/MechJeb2#via-ckan )
    * Persistent Rotation（如果你打算使用 Principia，就不要安装）
    * Procedural Fairings
    * Procedural Parts
    * RealAntennas
    * ROCapsules
    * ROEngines
    * ROSolar
    * ROTanks
    * RSS DateTime Formatter
    * Ven's Stock Revamp _或_ ReStock
      - （不要两个都装！你本来就会有 Ven's Core 和 Ven's New Parts，那两个装哪个都没问题）
    * _可选：_ Atmospheric Autopilot
    * _可选：_ Editor Extensions Redux
    * _可选：_ Filter Extensions
    * _可选：_ Kerbal Alarm Clock
    * _可选：_ Kerbal Renamer
    * _可选：_ Kerbal Wind（[来自 GitHub](https://github.com/RCrockford/KerbalWind/releases/tag/v1.0)）
    * _可选：_ KSC Switcher
    * _可选：_ Precise Maneuver
    * _可选：_ Procedural Fairings for Everything（从 GitHub 下载 [1.7 版本](https://github.com/KSP-RO/ProceduralFairings-ForEverything/releases)）
      - 这依赖于上面列出的 Procedural Fairings
    * _可选：_ RCS Build Aid
    * _可选：_ Trajectories
    * _可选：_ WASD Camera Editor（0.7.0.1 版）

6. 安装所选 Mod。暂时忽略建议和推荐。
7. 阅读[这篇带有偏见的对比](TestLiteVsTestFlight-zh)，决定你更愿意用 TestFlight 还是 TestLite。**不要**两个都装。
    * TestFlight 可以通过 CKAN 安装。
    * TestLite 可以通过 CKAN 安装，也可以从 github 获取：https://github.com/ec429/TestLite/releases
8. _可选_：安装 Principia。参见本 README 顶部的链接下载：https://github.com/mockingbirdnest/Principia/blob/master/README.md
    * **警告：**Principia 是对 KSP 的彻底改造，从根本上改变了游戏的运作方式。它可能引入一些 bug，而且即使它运行完美，也会让学习 RP-1 机制变得更加困难。如果你从未同时玩过 RP-1 和 Principia，请三思再三思之后再安装。
    * _Principia 是什么，我为什么要在意？_ 如果你是硬核轨道力学爱好者，并且一直遗憾 KSP 没有正确模拟轨道摄动和拉格朗日点，那么 Principia 就是为你准备的。如果你刚接触 RP-1，或者正挠头问「什么是拉格朗日点？」，那你大概应该跳过 Principia，专注于掌握游戏的其他所有机制。只有少数绕月轨道是稳定的，在卫星周围建立通信网络也只能维持几个月。阅读[这篇概述（侧边栏也有链接）](https://github.com/mockingbirdnest/Principia/wiki/Concepts)了解更多。
    * __注意__：Principia 与 Persistent Rotation 冲突，因为 Principia 为时间加速期间的旋转提供并实现了更真实的模型。

### 可选的视觉与音效 Mod
_注意：对于 EVE/RSSVE/Scatterer 视觉包，即使已有更新版本，也务必安装下面指定的特定版本，因为这些版本被确认可以正常协同工作。_

* EVE v1.8.0-2，来自 release：https://github.com/WazWaz/EnvironmentalVisualEnhancements/releases （注意 EVE 的说明中提到了配置，忽略那些说明，照本指南做）
* RSSVE v1.8.1-RC1，来自 release：https://github.com/KSP-RO/RSSVE/releases
* 在选择要下载的 `.zip` 时，你需要在高清（HR）与低清（LR）之间做出选择。文件夹的内容。（这大概是你唯一一次会_不_删除并替换、而是直接覆盖的情况）
* Scatterer v0.0621，来自 release：https://github.com/LGhassen/Scatterer/releases/tag/0.0621c （如果最新版本出现任何问题，请回退到 0.0610）

* Distant Object Enhancement v2.0.0.2，来自 release：https://github.com/TheDarkBadger/DistantObject/releases
* PlanetShine v0.2.6.3，来自 release：https://github.com/prestja/ksp-planetshine/releases/
* TUFX v1.0.2.3，来自 release：https://github.com/shadowmage45/TUFX/releases
    * 另见：[TUFX 设置调整](https://github.com/KSP-RO/RP-0/wiki/New-FAQs#i-cant-see-any-continents-in-map-view-or-the-continents-are-really-hard-to-see)
    * 不要复制 zip 文件中包含的 ModuleManager.4.1.3.dll。它会与可能更新版本的 ModuleManager 冲突
* RSS Correct Ultra High Resolution Unique Galaxy Background CubeMap，为 RSS 提供最佳、最真实的天空盒，从这里获取 [KSP 论坛的天空盒链接](https://forum.kerbalspaceprogram.com/index.php?/topic/166476-rss-correct-ultra-high-resolution-unique-galaxy-background-cubemap/)
用你惯用的纹理替换方式加载（已在 1.8 上用 CKAN 安装 TextureReplacer 测试过）
* AudioMuffler v2.6.1，来自 release：https://github.com/SerTheGreat/Audio-Muffler-Redux/releases

## §3：后续步骤
恭喜，你完成了。接下来你应该做这些：

1. 考虑尝试下面的一些可选安装步骤。
2. 也许可以从我们的[推荐附加 Mod 列表](Recommended-Extra-Mods-zh)再安装更多 Mod。请注意，那个页面混合了不同的 KSP 版本，其中一些信息可能不如本页新。如果两者相互矛盾，请以**本**页为准。
3. 如果你在玩 RP-1，请继续前往[新生涯设置](New-Career-Settings-zh)。
4. 考虑读一读关于你新安装的[一些深思](Proper-Care-and-Feeding-of-Your-Install-zh)。
5. 最后，向上滚动找到 wiki 侧边栏。「**Getting Started**」部分包含大量帮助与指导信息。建议你先通读 FAQ，然后逐步向下阅读教程和资源。

## §4：可选说明

### 隐藏未配置的部件
如果你想清理 VAB 中的部件列表，在 `GameData` 文件夹中创建名为 `NoNonRO`、`NoNonRP0` 的空文件夹，即可隐藏未针对 RO 和 RP1 正确配置的部件

### 获取最新的 Realism Overhaul
如果你想使用 RO 的最新更新，请执行以下操作：

2. 进入你的 `GameData` 文件夹，**彻底删除** `RealismOverhaul` 文件夹。
3. 从 Github 分支安装 RO：https://github.com/KSP-RO/RealismOverhaul
    * 如果你不确定该怎么做，请阅读这篇文章：[如何从 Github 安装 Mod](https://github.com/KSP-RO/RP-0/wiki/How-To-Install-a-Mod-From-Github)。
    * 你只需要把 `RealismOverhaul` 文件夹放进 `GameData`，不需要 `EngineGroupController` 文件夹。

在 2021 年 3 月的 discord 频道中曾提到，最新的 Realism Overhaul 实际上是其他一些 Mod 所必需的。

### 安装开发中的 RP-1
如果你想试用 RP-1 的开发中构建版本，请按以下步骤操作：

4. 进入你的 `GameData` 文件夹，**彻底删除** `RP-0` 文件夹
5. 从这里下载 RP-1 的 master 分支：https://github.com/KSP-RO/RP-0
6. 在下载的 zip 内，进入 `GameData` 文件夹，把 `RP-0` 文件夹复制到你安装的 `GameData` 文件夹中。
