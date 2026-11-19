**[English](RO-&-RP-1-Installation-for-1.6.1)** ｜ **中文** ｜ [中文目录](zh-index)

> [!WARNING]
> 本安装指南已过时，不适用于当前版本的 KSP。请参阅 https://github.com/KSP-RO/RP-1/wiki/Installation。

欢迎阅读 KSP 1.6.1 上 RSS、RO 与 RP-1 的安装说明。

不过目前我们强烈建议使用 1.7.3 版本的安装，其指南见[此处](https://github.com/KSP-RO/RP-0/wiki/RO-&-RP-1-Installation-for-1.7.3)。

请仔细阅读并遵循本详细指南的每一个字。RSS/RO/RP-1 复杂而脆弱。不严格照本指南执行会弄坏东西，并让你非常沮丧。

你将使用 CKAN 作为辅助安装的工具。在你安装真正重要的东西（RSS/RO/RP-1）时，CKAN 会建议你随它们一起安装一些额外的「推荐」和「建议」Mod。**不要**让它安装这些 Mod！请先把看起来有意思的记下来，我们稍后再处理它们。

再次强调，**绝对不要**允许 CKAN 安装*推荐*和*建议*的 Mod。当它询问你是否要安装这些时，取消勾选所有选项。

### 目录

**1. 主要安装步骤**

* [准备一份全新安装](#准备一份全新安装)
* [安装 Realism Overhaul](#安装-realism-overhaulro)
* [安装 Realistic Progression One](#安装-realistic-progression-onerp-1)
* [安装额外 Mod](#安装额外-mod)

**2. [后续步骤](#2后续步骤)**

**3. 可选步骤**

* [更新 Realism Overhaul](#更新-realism-overhaul)
* [安装开发中的 RP-1](#安装开发中的-rp-1)
* [隐藏未配置的部件](#隐藏未配置的部件)

## §1：主要安装步骤

**注意**：本指南针对 KSP 1.6.1。如果你想在 KSP 1.7.3 上安装，那些说明见[此处](RO-&-RP-1-Installation-for-1.7.3-zh)。

### 准备一份全新安装

1. 安装一份全新的 KSP 1.6.1。不要试图在旧的、已装 Mod 的 KSP 上覆盖安装。那样行不通。
2. 删除 Ships 文件夹及其子目录里的所有*文件*，但保留*文件夹*。因为 CKAN 很蠢，我们需要绕过它对无关紧要之事的一些愚蠢执念。
3. 安装 CKAN，并让它指向你新装的 KSP 1.6.1。
4. 告诉 CKAN 允许兼容的 KSP 版本 1.6、1.5、1.4 和 1.3[（截图）](https://camo.githubusercontent.com/30fe35af11109d24c53925c2b84e887060cca4dc/68747470733a2f2f63646e2e646973636f72646170702e636f6d2f6174746163686d656e74732f3331393835373232383930353434373433362f3533353633303639323130313635323530342f756e6b6e6f776e2e706e67)。

### 安装 Realism Overhaul（RO）
*注意：**不要**允许 CKAN 安装推荐/建议项。**永远不要**允许 CKAN 安装推荐/建议项。*

5. 通过 CKAN 安装真实太阳系（RSS）及其依赖项。 
6. 通过 CKAN 安装 Realism Overhaul 及其依赖项。 
   * 务必选中 FAR Continued。
7. 通过 CKAN 将 SmokeScreen 版本回退到 v2.8.1。自动安装的那个版本无法正常工作[（截图）](https://cdn.discordapp.com/attachments/512556137380315139/623208783522299914/2019-09-16_20-28-12.jpg)。
8. 启动 KSP，确认一切正常。

### 安装 Realistic Progression One（RP-1）
*注意：如果你想玩 RP-1 这个面向 RSSRO 的生涯 Mod，请按以下步骤操作。否则，如果你想在不装 RP-1 的情况下玩 RO，请跳过步骤 9-11，直接跳到步骤 12。*

 9. 通过 CKAN 安装 Realistic Progression One（RP-1）及其依赖项。再次强调，**不要**让 CKAN 安装推荐/建议项。
    * 务必选中 Custom Barn Kit - RO Build。
 10. 通过 CKAN 安装 Toolbar Controller Mod，以防它没有被自动安装
 11. 启动 KSP，确认一切正常。

### 安装额外 Mod
你记下的那些 Mod？CKAN 上的所有额外 Mod？对，我们现在就来安装它们。但首先，请阅读[推荐额外 Mod 列表](https://github.com/KSP-RO/RP-0/wiki/Recommended-Extra-Mods)，看看有没有中意的。 

*注意：如果你在玩 RP-1，**一定要读 Mod 列表**。从第 1、2、3 节中挑选并安装 Mod 是获得完整 RP-1 体验所必需的。*

 12. 列出所有可以通过 CKAN 安装的 Mod。一定要对照[官方额外 Mod 列表](https://github.com/KSP-RO/RP-0/wiki/Recommended-Extra-Mods)核对，确认它们不是那种应当通过 CKAN 之外的方式安装的 Mod。
 13. 用 CKAN 安装所有兼容 CKAN 的 Mod。
 14. 启动 KSP，确认一切正常。
 15. 安装所有非 CKAN 的 Mod。（不知道怎么从 Github 安装 Mod？[这里教你](https://github.com/KSP-RO/RP-0/wiki/How-To-Install-a-Mod-From-Github)。）
 16. 启动 KSP，确认一切正常。
  
**注意**：SSTU 在 KSP 1.6.1 中无法使用。你可以用 ROTanks 获得 SSTU 的贮箱，并用 ROEngines 获得其中一些引擎。（见上面的 Mod 列表。）另外，Community Tech Tree 不仅与 RP-1 不兼容，而且完全没用，因为 RP-1 使用自己的一套历史科技树。

## §2：后续步骤
恭喜，你完成了。接下来你应该做这些：

* 可以考虑试试下面的一些可选安装步骤。
* 如果你在玩 RP-1，请前往[新生涯设置](New-Career-Settings-zh)。
* 关于你的新安装，可以看看这些[深思熟虑的随想](Proper-Care-and-Feeding-of-Your-Install-zh)。
* 最后，向上滚动找到 wiki 侧边栏。「**Getting Started**」一节包含了大量帮助与指导信息。建议你先通读 FAQ，然后再依次学习教程和资源。

## §3：可选步骤

### 更新 Realism Overhaul
如果你想获得 Realism Overhaul 最新的改动，请按以下步骤操作：

 17. 从你的 GameData 文件夹中删除 RealismOverhaul 文件夹。
 18. 从这里下载 RO 的 Master 分支：https://github.com/KSP-RO/RealismOverhaul
 19. 在下载的 zip 内进入 GameData 文件夹，把 RealismOverhaul 文件夹复制到你已安装的 GameData 文件夹里。

### 安装开发中的 RP-1
如果你想试试 RP-1 的开发中版本，请按以下步骤操作：

 20. 从你的 GameData 文件夹中删除 RP-0 文件夹
 21. 从这里下载 RP-1 的 master 分支：https://github.com/KSP-RO/RP-0
 22. 在下载的 zip 内进入 GameData 文件夹，把 RP-0 文件夹复制到你已安装的 GameData 文件夹里。

### 隐藏未配置的部件
如果你想精简 VAB 里的部件列表，请按以下步骤操作：

 23. 在 GameData 文件夹中创建名为 NoNonRO 和 NoNonRP0 的空文件夹。这会让在生涯模式下未分别为 RO 和 RP-1 配置的部件在 VAB/SPH 中隐藏。未配置的部件在沙盒模式下仍然可见。
