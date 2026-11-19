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

2. 删除 `Ships` 文件夹及其子目录（包括 `@thumbs` 内）中的所有_文件_，但保留_文件夹_。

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

* [Ferram Aerospace Research Continued](https://github.com/dkavolis/Ferram-Aerospace-Research/releases/latest) v0.15.11.3 ~ v0.16.0.1（此处为_最新版_）

* Module Manager（包含在 _Kopernicus_ 中）

* Modular Flight Integrator（包含在 _Kopernicus_ 中）

* [Solver Engines Plugin](https://github.com/KSP-RO/SolverEngines/releases/tag/v3.8.0) v3.7.5~v3.8.0（此处为 v3.8.0）

* [Kerbal Joint Reinforcement - Continued](https://github.com/KSP-RO/Kerbal-Joint-Reinforcement-Continued/releases/tag/v3.5.0) v3.4.0~v3.5.0（此处为_最新版_）

* [Real Chute](https://github.com/StupidChris/RealChute/releases/tag/v1.4.8) v1.4.7.6~v1.4.8（此处为 v1.4.8）

* [Real Fuels](https://github.com/NathanKell/ModularFuelSystem/releases/latest) v12.8.5（此处为_最新版_）

  * 注意：_Real Fuels_ v12.8.5 会警告与 KSP 1.9.1 不兼容，但它仍可在 KSP 1.9.1 中正常使用。

* [Community Resource Pack](https://github.com/BobPalmer/CommunityResourcePack/releases) v1.4.1.0~v1.4.2（此处为_全部版本_）

  * 注意：根据 CKAN 与 `CRP.version`（位于 `GameData\CommunityResourcePack`），_Community Resource Pack_ v1.4.2 与 KSP 1.9.1 兼容，但其 GitHub 页面并未说明有兼容 KSP 1.9.1 的版本：v1.3.0.0 兼容 KSP 1.8，v1.4.1.0 兼容 KSP 1.10，v1.4.2 面向 KSP 1.11。你应自行选择要安装哪个版本。此外，v1.4.1.0~v1.4.2 在 KSP 1.9.1 下都能正常工作。

* [Real Heat](https://github.com/KSP-RO/RealHeat/releases/latest) v5.1（此处为_最新版_）

* [Real Plume](https://github.com/KSP-RO/RealPlume/releases/latest) v13.2.0~v13.3.2（此处为_最新版_）

* SmokeScreen

  * [SmokeScreen v2.8.14.0](https://ksp.sarbian.com/jenkins/job/SmokeScreen/87/artifact/SmokeScreen-2.8.14.0.zip)

  * [SmokeScreen-RO v2.8.12.0](https://ksp.sarbian.com/jenkins/job/SmokeScreen-RO/6/artifact/SmokeScreen-RO-2.8.12.0.zip)

  * 注意：v2.8.12.0 专为 _Realism Overhaul_ 制作，但面向 KSP 1.7.3；v2.8.14.0 面向 KSP 1.9.1，但并非专为 _Realism Overhaul_ 制作。

7. 下载 _Realism Overhual_ 的这些依赖，但现在先不要安装：

8. 按以下步骤安装第 7 步中的_依赖_：

  1、把 `FAR_0_16_0_1_Mader.zip\Ships` 复制到 _KSP 根目录_。

  2、只把 `FAR_0_16_0_1_Mader.zip\GameData\FerramAerospaceResearch` 复制到 `GameData` 文件夹，不要复制任何其他文件。

  3、只把 `RealFuels_v12.8.5.zip\GameData\RealFuels` 复制到 `GameData` 文件夹，不要复制任何其他文件。

9. 下载 [Realism Overhual](https://github.com/KSP-RO/RealismOverhaul/releases/latest)，并把 `RealismOverhaul-v12.8.1.zip` 中的_所有文件夹_复制到 _KSP 根目录_。
