**[English](RP-1-Installation-for-1.9.1)** ｜ **中文** ｜ [中文目录](zh-index)

# **CKAN 安装（尚未完成）**

欢迎阅读 KSP 1.9.1 上 RSS、RO 与 RP-1 的安装说明。

RSS/RO/RP-1 既复杂又脆弱。请仔细阅读并遵循这份详细指南的每一个字。

不严格照做会弄坏东西，并让你非常沮丧。与以往的指南不同，这是一份完整指南，不仅安装核心 RO/RP-1，还包括与之配套使用的必备额外 Mod。因此它很长。不要被长度吓到；多出来的文字是为了更好地手把手带你走完整个流程。

### **目录**

方法 1：通过 CKAN（自动安装）

1. 主要安装说明

[方法 2：通过 GitHub（手动安装）](https://github.com/KSP-RO/RP-0/wiki/RP-1-Installation-for-1.9.1#Method-2-via-github-manual-installation)

1. [安装前的准备](https://github.com/KSP-RO/RP-0/wiki/RP-1-Installation-for-1.9.1#1-preparing-for-installing)

2. [安装 _Real Solar System_](https://github.com/KSP-RO/RP-0/wiki/RP-1-Installation-for-1.9.1#2-install-real-solar-system)

3. [安装 _Realism Overhual_](https://github.com/KSP-RO/RP-0/wiki/RP-1-Installation-for-1.9.1#3-install-realism-overhual)

4. [安装 _Realistic Progression One_](https://github.com/KSP-RO/RP-0/wiki/RP-1-Installation-for-1.9.1#4-install-realistic-progression-one)

[额外 Mod 安装](https://github.com/KSP-RO/RP-0/wiki/RP-1-Installation-for-1.9.1#essential-extra-mods)（通过 CKAN。如果你想不用 CKAN 安装这些，可以自行搜索其下载链接）

[安装之后](https://github.com/KSP-RO/RP-0/wiki/RP-1-Installation-for-1.9.1#after-installasion)

## **方法 2：通过 GitHub（手动安装）**

### **§1. 安装前的准备**

1. 全新安装一份 KSP 1.9.1。不要试图在已装 Mod 的旧 KSP 上覆盖安装。

* 注意：如果这是 Steam 管理的副本，请重命名或移动游戏目录（位于 `Steam/steamapps/common/` 下），让 Steam 找不到你已装 Mod 的安装，以免它尝试覆盖或改动它。

2. 删除 `Ships` 文件夹及其子目录（包括 `@thumbs` 内）中的所有*文件*，但保留*文件夹*。

### **§2. 安装 _Real Solar System_**

3. 下载以下硬性依赖并相应安装：

* [Kopernicus Planetary Modifier](https://github.com/Kopernicus/Kopernicus/releases)

* Module Manager（包含在 _Kopernicus_ 中）

* [KSCSwitcher](https://github.com/KSP-RO/KSCSwitcher/releases) —— 通过追踪站视图增加了大量可供选择的发射场

* [RSSDateTimeFormatter](https://github.com/KSP-RO/RSSTimeFormatter/releases) —— 修正真实太阳系从 1950 年开始的时间方案显示，并让默认日历显示正确的年、月、日。

4. 下载并安装最新版 RealSolarSystem 本体：

* [https://github.com/KSP-RO/RealSolarSystem/releases](https://github.com/KSP-RO/RealSolarSystem/releases)

5. 从贴图仓库下载并安装 RealSolarSystem 的贴图包。可选的包包括 2k、4k 或 8k 分辨率 —— 你只需要其中一个！

* [https://github.com/KSP-RO/RSS-Textures/releases](https://github.com/KSP-RO/RSS-Textures/releases)

### **§3. 安装 _Realism Overhual_**

6. 安装 _Realism Overhual_ 的这些依赖：

* [Advanced Jet Engine](https://github.com/KSP-RO/AJE/releases/tag/v2.15.0) v2.15.0

* [Ferram Aerospace Research Continued](https://github.com/dkavolis/Ferram-Aerospace-Research/releases/latest) v0.15.11.3 ~ v0.16.0.1（此处为*最新版*）

* Module Manager（包含在 _Kopernicus_ 中）

* Modular Flight Integrator（包含在 _Kopernicus_ 中）

* [Solver Engines Plugin](https://github.com/KSP-RO/SolverEngines/releases/tag/v3.8.0) v3.7.5~v3.8.0（此处为 v3.8.0）

* [Kerbal Joint Reinforcement - Continued](https://github.com/KSP-RO/Kerbal-Joint-Reinforcement-Continued/releases/tag/v3.5.0) v3.4.0~v3.5.0（此处为*最新版*）

* [Real Chute](https://github.com/StupidChris/RealChute/releases/tag/v1.4.8) v1.4.7.6~v1.4.8（此处为 v1.4.8）

* [Real Fuels](https://github.com/NathanKell/ModularFuelSystem/releases/latest) v12.8.5（此处为*最新版*）

  * 注意：*Real Fuels* v12.8.5 会警告与 KSP 1.9.1 不兼容，但它仍可在 KSP 1.9.1 中正常使用。

* [Community Resource Pack](https://github.com/BobPalmer/CommunityResourcePack/releases) v1.4.1.0~v1.4.2（此处为*全部版本*）

  * 注意：根据 CKAN 与 `CRP.version`（位于 `GameData\CommunityResourcePack`），*Community Resource Pack* v1.4.2 与 KSP 1.9.1 兼容，但其 GitHub 页面并未说明有兼容 KSP 1.9.1 的版本：v1.3.0.0 兼容 KSP 1.8，v1.4.1.0 兼容 KSP 1.10，v1.4.2 面向 KSP 1.11。你应自行选择要安装哪个版本。此外，v1.4.1.0~v1.4.2 在 KSP 1.9.1 下都能正常工作。

* [Real Heat](https://github.com/KSP-RO/RealHeat/releases/latest) v5.1（此处为*最新版*）

* [Real Plume](https://github.com/KSP-RO/RealPlume/releases/latest) v13.2.0~v13.3.2（此处为*最新版*）

* SmokeScreen

  * [SmokeScreen v2.8.14.0](https://ksp.sarbian.com/jenkins/job/SmokeScreen/87/artifact/SmokeScreen-2.8.14.0.zip)

  * [SmokeScreen-RO v2.8.12.0](https://ksp.sarbian.com/jenkins/job/SmokeScreen-RO/6/artifact/SmokeScreen-RO-2.8.12.0.zip)

  * 注意：v2.8.12.0 专为 _Realism Overhaul_ 制作，但面向 KSP 1.7.3；v2.8.14.0 面向 KSP 1.9.1，但并非专为 _Realism Overhaul_ 制作。

7. 下载 _Realism Overhual_ 的这些依赖，但现在先不要安装：

8. 按以下步骤安装第 7 步中的*依赖*：

  1、把 `FAR_0_16_0_1_Mader.zip\Ships` 复制到 *KSP 根目录*。

  2、只把 `FAR_0_16_0_1_Mader.zip\GameData\FerramAerospaceResearch` 复制到 `GameData` 文件夹，不要复制任何其他文件。

  3、只把 `RealFuels_v12.8.5.zip\GameData\RealFuels` 复制到 `GameData` 文件夹，不要复制任何其他文件。

9. 下载 [Realism Overhual](https://github.com/KSP-RO/RealismOverhaul/releases/latest)，并把 `RealismOverhaul-v12.8.1.zip` 中的*所有文件夹*复制到 *KSP 根目录*。

### **§4 安装 _Realistic Progression One_**

**此处的步骤不一定需要逐步完成。接下来的步骤基于 RP-1 1.8.1 的安装步骤、RP-0 的 Mod 列表、Bilibili 上两位 UP 主（身份类似 Youtuber）的专栏，以及我自己的经验。我会为这些 Mod 写一段简短介绍。**

10. 然后安装这些 Mod（第 10~12 步中的 Mod 是 _Realistic Progression Zero_ 的*依赖*）：

* [Community Tech Tree](https://github.com/post-kerbin-mining-corporation/CommunityTechTree/latest) v1.3.4.1~1.3.4.3（此处为*最新版*）

  _Community Tech Tree_ 是一个旨在以包容且可扩展的方式扩充原版科技树、以容纳众多社区 Mod 的 Mod。它为指令舱、热管理、离子发动机、核能与核推进等提供了新的、扩展的分支，以及许多其他有用的节点。

* [Retractable Lifting Surface](https://github.com/linuxgurugamer/RetractableLiftingSurface/releases/latest) v0.2.0~0.2.1.1（此处为*最新版*）

  这是一个小型模块，可让你拥有折叠机翼或其他可收放的升力面。它支持一体化控制面（目前仅一个）。

* [Ven's Stock Part Revamp](https://github.com/Kerbas-ad-astra/Stock-Revamp/releases/latest) v1.15.1（此处为*最新版*）

  这个部件包替换了若干原版贴图与模型，希望能让它们更美观。

* [Contract Configurator](https://github.com/jrossignol/ContractConfigurator/releases/latest) v1.29.0~1.30.5（此处为*最新版*）

  一个基于配置文件创建新合同的解决方案！

* [Custom Barn Kit](https://ksp.sarbian.com/jenkins/job/CustomBarnKit/43/artifact/CustomBarnKit-1.1.20.0.zip)

  一个小插件，用于修改与生涯、科学、建筑升级费用以及各种功能解锁时机相关的一批参数。

11. 下载这些 *Mod*，但现在先不要安装：

* [SXTContinued](https://github.com/linuxgurugamer/SXTContinued/releases/latest) v0.3.29.3~0.3.29.5（此处为*最新版*）

  SXT -Stock eXTension：「我的目标是做一个内存占用轻量的『仿原版』扩展包，完全依靠 MODEL{} 引用 Squad 的贴图，做到物超所值。这意味着 RAM 占用可以压到尽可能低。」（摘自 *Forum*）

* [Firespitter Core & FiresPitter Resource Config](https://github.com/snjo/Firespitter/releases/latest) v7.17（此处为*最新版*）

  为 Kerbal Space Program 提供螺旋桨飞机与直升机部件。功能丰富的插件，被众多 Mod 使用。

  * 注意：*Firespitter Core* 与 _FiresPitter Resource Config_ 是 _Firespitter_ Mod 的两个部分，所以你只需下载一个文件（即 `Firespitter_7.17.zip`）。

12. 按以下步骤安装第 11 步中的 *Mod*：

  1、只把 `SXTContinued-1.8.0-0.3.29.5.zip\GameData\SXT` 文件夹复制到 `GameData` 文件夹，不要复制任何其他文件。

  2、只把 `Firespitter_7.17.zip\Firespitter\Plugins\Firespitter.dll` 复制到 `GameData\Firespitter\Plugins` 文件夹，不要复制任何其他文件。

  3、只把 `Firespitter_7.17.zip\Firespitter\Resources` 文件夹复制到 `GameData\Firespitter` 文件夹，不要复制任何其他文件夹。

13. 接下来安装这些 Mod（它们是 _Realism Overhaul_ 的*推荐项*，也是 _Realistic Progression Zero_ 的*必需项*）：

* [B9 Procedural Wings](https://github.com/Rafterman82/B9-PWings-Fork/releases/latest) v1.00(v1.0.0)（此处为*最新版*）

  在编辑器的气动（Aero）分类中找到这些部件；按「j」调出部件设置；在滑条上，左键点击两侧按钮会大幅调整，右键点击则小幅调整并可微调；提供了一种替代贴图，你也可以按需覆盖贴图；附带一架测试飞机，其控制面已配置好扰流板、levcons、鸭翼、襟翼等。该飞机在原版气动下可正常工作，使用 FAR 时可作为参考，或用来测试该 Mod 是否正常运作。

* [Deadly Reentry Continued](https://github.com/Starwaster/DeadlyReentry/releases/latest) v7.8.0（此处为*最新版*）

  _Deadly Reentry_ 平衡部件的热学属性；部件过热可能会起火（或开始熔化；取决于它们按逻辑是否可燃）；若部件与 Kerbal 在过长时间内承受过大过载，可能会失效或死亡。

* [Hangar Extender](https://github.com/linuxgurugamer/FShangarExtender/releases/latest) v3.6.0（此处为*最新版*）

  该插件扩展了在 SPH 或 VAB 中建造时的可用区域，让你可以在建筑外或建筑上方建造。适用于建造大型航空母舰或高大的火箭。

* [MechJeb 2](https://ksp.sarbian.com/jenkins/job/MechJeb2-Release/25/artifact/MechJeb2-2.9.2.0.zip) v2.9.2（此处为 v2.9.2）

  _Anatid Robotics_ 与 _Multiversal Mechatronics_ 自豪地呈现首个飞行辅助自动驾驶仪：MechJeb

  大名鼎鼎的 *MJ*，无需我多言。

* [Procedural Fairings](https://github.com/KSP-RO/ProceduralFairings/releases/latest) v1.8.1~1.8.3（此处为*最新版*）

  _Procedural Fairings_ 是一个能自动为任意所附载荷重新成形的整流罩 Mod。

* [Procedural Fairings - For Everything](https://github.com/KSP-RO/ProceduralFairings-ForEverything/releases/latest) v0.3.0（无 1.9.1 版本）（此处为*最新版*）

  *Procedural Fairings For Everything*（PFFE）替换或补充各 Mod 中的整流罩与整流罩底座，改用 Procedural Fairings，而不是原版整流罩，或其他 Mod 为自家包添加整流罩的种种方式。较新的版本还支持原版部件变体，以及 Textures Unlimited 的着色。

* [Procedural Parts](https://github.com/KSP-RO/ProceduralParts/releases/latest) v2.0~2.1.2（此处为*最新版*）

  _Procedural Parts_ 让你可以程序化生成一系列不同尺寸与形状的部件。这些部件完全可调，可对形状、表面贴图和其他参数进行多种自定义。

* _RemoteTech_ 或 _RealAntennas_

  [RemoteTech](https://github.com/RemoteTechnologiesGroup/RemoteTech/releases/tag/1.9.6) v1.9.6（此处为 v1.9.6）

  _RemoteTech_ 是 Squad 的《Kerbal Space Program》（KSP）的一个改造 Mod，它彻底改造了无人航天计划。做法是要求无人飞行器必须与肯尼迪航天中心（KSC）保持连接才能被控制。这增加了一层新的难度，弥补了没有在乘成员的不足。它还加入了信号延迟。

  [RealAntennas](https://github.com/DRVeyl/RealAntennas/releases/latest) v1.1~1.3.0（此处为*最新版*）

  该 Mod 的主要动机是取代 KSP 中「单个天线拥有一个『射程』值、该值推测由其增益和发射功率推导」的观念。KSP 原版 CommNet 暴露的接口不足以在不替换若干层类的情况下改变这一行为。

  * 注意：RemoteTech 不是 RP-1 的依赖（尽管它在 _Realism Overhaul_ 的*推荐项*中）。你可以用 RealAntennas 代替 RemoteTech。

* _TestFlight_ 或 _Test Lite_

  阅读[这篇带倾向性的对比](TestLiteVsTestFlight-zh)，决定你更想用 TestFlight 还是 TestLite。不要两个都装。

  [TestFlight Core](https://github.com/KSP-RO/TestFlight/releases/latest) v12.0.0（此处为*最新版*）

  _TestFlight_ 是 Kerbal Space Program 的一个附加组件，它模拟通过对航天硬件进行飞行测试来提高其可靠性的效果。

  * 注意：你只需要下载 TestFlight Core！不需要 Stock Config！RP-1 中的火箭发动机有自己的配置。

  [Test Lite](https://github.com/ec429/TestLite/releases)

 _TeatLite_ 是 TestFlight 等其他部件失效 Mod 的轻量替代，以牺牲可配置性与可扩展性换取简洁和（希望如此）更好的性能。它设计为与 _Realism Overhaul_ 系列 Mod 配合使用。

  * 注意：*Test Lite* 的安装方式与其他 Mod 略有不同。如果你想安装，这篇教程也许能帮到你：[如何从 GitHub 安装 Mod](https://github.com/KSP-RO/RP-0/wiki/How-To-Install-a-Mod-From-Github)

* [Textures Unlimited](https://github.com/shadowmage45/TexturesUnlimited/releases) v1.5.10.25（此处为*最新版*）

  _Textures Unlimited_ 附加组件为 KSP 带来 Unity 5 Standard 着色器功能，并提供一套用于加载着色器与模型资源包的实用工具，以及大量支持它们的着色器与贴图相关函数。它本身不添加任何新部件或贴图，而是供那些不想自行开发插件代码或着色器的其他 Mod 使用与分发。

* [Principia](https://forum.kerbalspaceprogram.com/index.php?/topic/162200-*)（最新版本）（此链接为其论坛帖链接）

  该 Mod 旨在用更高阶的辛积分器取代 KSP 不稳定的物理积分，并在此过程中加入 n 体牛顿引力。

  * 注意：这个 Mod 同样不是 RP-1 的依赖。Principia 与 Persistent Rotation 冲突，因为 Principia 提供并实现了时间加速期间更真实的旋转模型。

  * **警告：** Principia 是对 KSP 的彻底改造，从根本上改变了游戏的运作方式。它可能引入一些 bug，而且即便完美运行，也会让学习 RP-1 机制变得更困难。如果你从未同时玩过 RP-1 和 Principia，安装前请三思、再三思。
  * *Principia 是什么，我为什么要关心？* 如果你是硬核轨道力学爱好者，并且一直惋惜 KSP 没有正确模拟轨道摄动和拉格朗日点，那么 Principia 就是为你准备的。如果你刚开始接触 RP-1，或者正挠头问「什么是拉格朗日点？」，那你大概应该跳过 Principia，专注于掌握其他所有游戏机制。月球周围只有少数轨道是稳定的，在月球周围建立通信网络也只能维持几个月。更多信息请阅读[这篇概览（侧边栏也有链接）](https://github.com/mockingbirdnest/Principia/wiki/Concepts)。

14. 然后安装 [Realistic Progression One](https://github.com/KSP-RO/RP-0/releases)。

注意：KCT（*Kerbal Construction Time*）现已整合进 RP-1，无需作为单独的 Mod 安装。

现在你已安装 *Realistic Progression One*，但也许这对你来说还不够。只有 RO/RP-1 永远不够。你可能还想要更多 Mod。本节包含最必需的一些 Mod 的详细安装说明。

如果你不想读这份清单，可以直接从[安装之后](https://github.com/KSP-RO/RP-0/wiki/RP-1-Installation-for-1.9.1#after-installasion)继续安装步骤

## **必备额外 Mod**

***注意：本部分是为 KSP 1.8.1 写的，但本部分中的 Mod 与 KSP 1.9.1 兼容/有对应版本。为了确保你能在 CKAN 中看到它们，请让 CKAN 允许 1.8、1.7 和 1.6 的兼容 KSP 版本。***

1. 打开 CKAN，进入 Settings → CKAN Settings。

2. 找到 Metadata Repositories 列表，按 New。

3. 选择名为 `MechJeb2-dev` 的那一项，确认它已加入列表。

4. 关闭设置，按刷新按钮。

5. 选择以下 Mod：

  * KRASH

  * Kerbal Engineer Redux

  * Kerbalism - RealismOverhaul Config

  * KSP Wheel

  * Mechjeb 2 - DEV RELEASE  ( https://github.com/MuMech/MechJeb2#via-ckan )

  * Persistent Rotation（如果打算使用 Principia 就不要安装）

  * ROCapsules

  * ROEngines

  * ROSolar

  * ROTanks

  * *可选：* Atmospheric Autopilot

  * *可选：* Editor Extensions Redux

  * *可选：* Filter Extensions

  * *可选：* Kerbal Alarm Clock

  * *可选：* Kerbal Renamer

  * *可选：* Kerbal Wind（[来自 GitHub](https://github.com/RCrockford/KerbalWind/releases/tag/v1.0)）

  * *可选：* Precise Maneuver

  * *可选：* RCS Build Aid

  * *可选：* Trajectories

  * *可选：* WASD Camera Editor（版本 0.7.0.1）

6. 安装选中的 Mod。暂时忽略建议与推荐项。

7. 可选的画面与音效 Mod

*注意：对于 EVE/RSSVE/Scatterer 画面包，务必安装下面指定的具体版本，即使已有新版本，因为已知这些版本能正常协同工作。*

* EVE v1.8.0-2，来自 release：https://github.com/WazWaz/EnvironmentalVisualEnhancements/releases （注意 EVE 的说明里提到了配置文件，请忽略那些说明，照这里的做）

* RSSVE v1.8.1-RC1，来自 release：https://github.com/KSP-RO/RSSVE/releases

* 在选择要下载的 `.zip` 时，你需要在高清（HR）与低清（LR）之间做选择，即该文件夹的内容。（这大概是你唯一一次*不*采用「删掉再替换」而是直接覆盖的场合）

* Scatterer v0.0621，来自 release：https://github.com/LGhassen/Scatterer/releases （如果最新版本出现任何问题，请回退到 0.0610）

* Distant Object Enhancement v2.0.0.2，来自 release：https://github.com/TheDarkBadger/DistantObject/releases

* PlanetShine v0.2.6.3，来自 release：https://github.com/prestja/ksp-planetshine/releases/

* TUFX v1.0.2.3，来自 release：https://github.com/shadowmage45/TUFX/releases

    * 另见：[TUFX 设置调整](https://github.com/KSP-RO/RP-0/wiki/New-FAQs#i-cant-see-any-continents-in-map-view-or-the-continents-are-really-hard-to-see)

    * 不要复制 zip 文件中包含的 ModuleManager.4.1.3.dll，它会与可能存在的更新版 ModuleManager 冲突

* AudioMuffler v2.6.1，来自 release：https://github.com/SerTheGreat/Audio-Muffler-Redux/releases

## **安装之后**

1. 启动 KSP，确认游戏能运行。新建一个沙盒或生涯模式，检查有没有明显异常或爆炸。

2. 也许还可以从我们的[推荐额外 Mod 列表](https://github.com/KSP-RO/RP-0/wiki/Recommended-Extra-Mods)安装更多 Mod。注意那一页混合了多个 KSP 版本，其中有些信息可能不如本页新。若两者相互矛盾，以本页为准。

3. 如果你玩的是 RP-1，请前往[新生涯设置](https://github.com/KSP-RO/RP-0/wiki/New-Career-Settings)。

4. 不妨读读一些关于你新安装的[深思随想](https://github.com/KSP-RO/RP-0/wiki/Proper-Care-and-Feeding-of-Your-Install)。

5. 最后，向上滚动找到 wiki 侧边栏。「**Getting Started**」部分包含大量帮助与指导信息。建议你先通读 FAQ，然后依次往下阅读教程与资源。
