**[English](RO-&-RP-1-Installation-for-1.7.3)** ｜ **中文** ｜ [中文目录](zh-index)

> [!WARNING]
> 本安装指南已过时，不适用于当前版本的 KSP。请参阅 https://github.com/KSP-RO/RP-1/wiki/Installation。

欢迎阅读在 KSP 1.7.3 上安装 RSS、RO 与 RP-1 的安装说明。

## 此版本的 KSP 与 KSP-RO 已不再受支持。请迁移到 KSP 1.10 及配套版本。1.7.x 的安装不会获得任何支持。

请仔细阅读并遵循这份详细指南的每一个字。RSS/RO/RP-1 复杂而脆弱。不严格照本指南执行会弄坏东西，并让你非常沮丧。

你将使用 CKAN 作为辅助安装的工具。在你安装真正重要的东西（RSS/RO/RP-1）时，CKAN 会建议你随它们一起安装一些额外的「推荐」和「建议」Mod。**不要**让它现在就安装这些 Mod！请改为把看起来有意思的记下来，我们稍后再处理它们。

再次强调，**绝对不要**允许 CKAN 安装*推荐*和*建议*的 Mod。当它询问你是否要安装这些时，取消勾选所有选项。

在每组重大改动之前保留一份备份也是明智之举。

### 目录

**1. 主要安装步骤**

* [准备一份全新安装](#准备一份全新安装)
* [安装 Realism Overhaul](#安装-realism-overhaul)
* [安装 Realistic Progression One（RP-1）](#安装-realistic-progression-onerp-1)
* [安装额外 Mod](#安装额外-mod)

**2. [后续步骤](#2后续步骤)**

**3. 可选步骤**

* [更新 Realism Overhaul](#更新-realism-overhaul)
* [安装开发中的 RP-1](#安装开发中的-rp-1)
* [隐藏未配置的部件](#隐藏未配置的部件)

## §1：主要安装步骤

**注意**：本指南针对 KSP 1.7.3。如果你想在 KSP 1.6.1 上安装，那些说明见[此处](RO-&-RP-1-Installation-for-1.6.1-zh)。

### 准备一份全新安装

1. 安装一份全新的 KSP 1.7.3 副本。不要试图在你旧的、已装 Mod 的 KSP 之上安装。如果这是 Steam 管理的副本，请重命名游戏目录（位于 ...Steam/steamapps/common/），这样后续的改动就不会修改你的安装。
2. 删除 Ships 文件夹及其子目录里的所有*文件*，但保留*文件夹*。这是因为 CKAN 很蠢，我们需要绕过它对无关紧要之事的一些愚蠢执念。
3. 安装 CKAN，并让它指向你新装的 KSP 1.7.3。
4. 告诉 CKAN 允许兼容的 KSP 版本 1.7、1.6、1.5、1.4 和 1.3[（截图）](https://camo.githubusercontent.com/30fe35af11109d24c53925c2b84e887060cca4dc/68747470733a2f2f63646e2e646973636f72646170702e636f6d2f6174746163686d656e74732f3331393835373232383930353434373433362f3533353633303639323130313635323530342f756e6b6e6f776e2e706e67)。

### 安装 Realism Overhaul
_注意：**不要**允许 CKAN 安装推荐/建议项。**永远不要**允许 CKAN 安装推荐/建议项。_

5. 通过 CKAN 安装真实太阳系（RSS）及其依赖项。
6. 通过 CKAN 安装 Realism Overhaul 及其依赖项。
   * 务必选中 FAR Continued。
   * 务必选中 SmokeScreen - Realism Overhaul。
7. 启动 KSP，确认一切正常。

### 安装 Realistic Progression One（RP-1）
_注意：如果你想玩 RP-1 这个面向 RSS+RO 的生涯 Mod，请按以下步骤操作。否则，如果你想在不装 RP-1 的情况下玩 RO，请跳过步骤 8-10，直接跳到步骤 11。_
 
8. 通过 CKAN 安装以下内容：（再次强调，**不要**让 CKAN 安装推荐/建议项！）
    * Click Through Blocker
    * Contract Configurator
    * Custom Barn Kit - RO Build
    * Deadly Reentry Continued
    * DMagic Orbital Science
    * DMModuleScienceAnimateGeneric
    * Firespitter Core
    * Firespitter Resources config
    * Kerbal Construction Time-1.7.3
    * MagiCore
    * Retractable Lifting Surface Module
    * Toolbar Controller
    * Ven's Stock Part Revamp
    * Ven's Stock Part Revamp Core
    * Ven's New Parts


9. 从 Github 安装 SXTContinued：https://github.com/linuxgurugamer/SXTContinued
    * 注意：安装完成后，你需要打开新装好的 SXT 文件夹，并双击 `Windows_CopyTextures.bat` 文件。如果你不在 Windows 上，那里应该会有一个 bash 脚本。如果你不确定自己在做什么（或为什么要这么做），请阅读该 Github 仓库中的 README。
10. 从 Github 安装 RP-1 发行版：https://github.com/KSP-RO/RP-0/releases/tag/1.4
11. 启动 KSP，确认一切正常。

### 安装额外 Mod
你记下的那些 Mod？CKAN 上的所有额外 Mod？对，我们现在就来安装它们。但首先，请阅读[推荐额外 Mod 列表](https://github.com/KSP-RO/RP-0/wiki/Recommended-Extra-Mods)，看看有没有中意的。

_注意：如果你在玩 RP-1，**一定要读 Mod 列表**。从第 1、2、3 节中挑选并安装 Mod 是获得完整 RP-1 体验所必需的。_

 11. 列出所有可以通过 CKAN 安装的 Mod。一定要对照[官方额外 Mod 列表](https://github.com/KSP-RO/RP-0/wiki/Recommended-Extra-Mods)核对，确认它们不是那种应当通过 CKAN 之外的方式安装的 Mod。
     * **注意**：这份列表是为 KSP 1.6.1 编写的。虽然所有东西*应该*也能在 1.7.3 上工作，但某些 Mod 可能需要你费一番功夫、发挥一些创造力，才能得到一份能用的安装。如果你不想应付这些，请改为安装面向 KSP 1.6.1 的 RP-1。
 12. 用 CKAN 安装所有兼容 CKAN 的 Mod。
 13. 启动 KSP，确认一切正常。
 14. 安装所有非 CKAN 的 Mod。（不知道怎么从 Github 安装 Mod？[这里教你](https://github.com/KSP-RO/RP-0/wiki/How-To-Install-a-Mod-From-Github)。）
 15. 启动 KSP，确认一切正常。

**注意**：SSTU 在 KSP 1.7.3 中无法工作。你可以用 ROTanks 获得 SSTU 的贮箱，并用 ROEngines 获得其中一部分发动机。（阅读上面的 Mod 列表。）此外，Community Tech Tree 不兼容。RP-1 使用它自己的、基于历史的科技树。这会覆盖 CTT，最好把它排除在外。

## §2：后续步骤
恭喜，你完成了。接下来你应该做这些：

* 考虑尝试下面的一些可选安装步骤。
* 如果你在玩 RP-1，请前往[新生涯设置](New-Career-Settings-zh)。
* 关于你的新安装，可以看看一些[用心的思考](Proper-Care-and-Feeding-of-Your-Install-zh)。
* 最后，向上滚动找到 wiki 侧边栏。「**Getting Started**」一节包含大量用于求助与指导的信息。建议你先通读 FAQ，然后依次往下阅读教程与资源。

## §3：可选步骤

### 更新 Realism Overhaul
如果你想获得 Realism Overhaul 最新的改动，请按以下步骤操作：

 16. 从你的 GameData 文件夹中删除 RealismOverhaul 文件夹。
 17. 从此处下载 RO 的 Master 分支：https://github.com/KSP-RO/RealismOverhaul
 18. 在下载的 zip 中，进入 GameData 文件夹，将 RealismOverhaul 文件夹复制到你已安装的 GameData 文件夹中。

### 隐藏未配置的部件
如果你想整理 VAB 中的部件列表，请按以下步骤操作：

 19. 在你的 GameData 文件夹中新建名为 NoNonRO 和 NoNonRP0 的空文件夹。这会在生涯模式下于 VAB/SPH 中隐藏那些未分别针对 RO 和 RP-1 配置的部件。未配置的部件在沙盒模式下仍然可见。
