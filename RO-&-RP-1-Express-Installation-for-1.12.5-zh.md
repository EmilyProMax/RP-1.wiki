**[English](RO-&-RP-1-Express-Installation-for-1.12.5)** ｜ **中文** ｜ [中文目录](zh-index)

## §1：安装准备

1. 将你现有的 KSP 副本移动到一个与 KSP 最初安装目录分开的目录中，以免它被 Steam/PD/Epic 卸载或改动。
2. 安装一份全新的 KSP 1.12.5（1.12.4 和 1.12.3 也可以）。不要尝试在旧的、已装 Mod 的 KSP 上覆盖安装。为确保无误，你的 GameData 文件夹中必须只有 Squad 文件夹。（如果你有 DLC，则还有 SquadExpansion）
   * 如果你通过 Steam 购买 KSP，且尚未更新到 1.12.5，请先更新，然后卸载并重新安装 KSP。
   * 如果你通过 Private Division/KSP Store 购买 KSP，请从那里获取新的下载。（他们关闭网站后可能就无法再获取了）
   * 如果你通过 Epic Games 商店购买 KSP，且尚未更新到 1.12.5，请先更新，然后卸载并重新安装 KSP。
3. 将你新的 RO/RP-1 KSP 副本移动到一个与 KSP 最初安装目录分开的目录中，以免它被 Steam/PD/Epic 卸载或改动。
   * 对于 Windows 上的 Steam 用户，应将该副本移出 `C:\Program Files (x86)\Steam\steamapps\common\Kerbal Space Program`
   * 对于 Windows 上的 Epic Games 用户，应将该副本移出 `C:\Program Files\Epic Games\Kerbal Space Program`
4. [下载 CKAN](https://github.com/KSP-CKAN/CKAN/releases/latest) 并[将其指向你新安装的 KSP 1.12.5](https://github.com/KSP-CKAN/CKAN/wiki/User-guide#Adding-game-folders)。

## §2：主安装

> [!WARNING]
> 如果你打算安装 Sol 或 RSS-Reborn 而不是官方支持的 RSS，请按照 ballisticfox 在[他们的 Discord 服务器](https://discord.gg/H6JMRyPxpT)上的[教程](https://discord.com/channels/1155248133262024745/1155252072908861601/1489794288224047219)操作。KSP-RO 的 [Discord 服务器](https://discord.gg/V73jjNd)不提供对 Sol 或 RSS-Reborn 的支持，它们可能会导致 RP-1 的某些方面出现问题。Blackrack 的体积云在 RSS 中不可用。

<img align="right" width="300" src="https://github.com/user-attachments/assets/9226f213-1b94-4349-9a95-952e7602ae59">

1. 在 CKAN 中点击「Refresh」按钮。
2. **在 CKAN 中依次进入「Settings」->「Compatible Game Versions」，并且 _只_ 勾选 1.12。**
3. 在 CKAN 中搜索并 <u>只</u>选中 **Express Install Realism Overhaul/Realistic Progression 1 (RO/RP-1)**。（确认其中包含 Express；如果你无法点击它，说明你某一步做错了，需要重新阅读这些说明）
4. 点击绿色的「Apply」按钮，切换到「Changeset」标签页。
5. 再次点击「Apply」确认。
6. 你会看到一组推荐 Mod。这些是我们建议随 RO/RP-1 一起安装的 Mod，因此默认处于选中状态。不过，你可以取消选择任何不想安装的 Mod，但我们鼓励你保留默认值。完成后点击「Continue」。

<img align="right" width="400" src="https://github.com/user-attachments/assets/847f50cd-3ab0-47d8-88bd-adfe908d1e31">

7. 你会看到图形级别选项。根据你电脑的性能和内存来选择。「Medium」应能适用于除最慢的电脑或内存小于 16 GB 的电脑之外的所有电脑。如果你有 32 GB 或更多内存，且 CPU 和 GPU 速度相当快，请选择「High」。
8. 你会看到生涯模式选项。你可以选择 RP-1（推荐，如果你既想玩生涯模式又想玩沙盒模式），或选择「No Career」。
9. 再次点击「Continue」，所有 Mod 都会下载并安装。**注意**：这需要一些时间，因为即使是最小安装也涉及数 GB 的下载，而选择「High」画质则会多得多。

## §3：CKAN 弹窗
* 弹出「The following mods have had their metadata changed since last update」（自上次更新以来，以下 Mod 的元数据已发生变化）：直接点击「Yes」即可，它会很快完成，几乎没有影响。
* 弹出「Module Ferram Aerospace Research Continued wants to overwrite the following...」（Module Ferram Aerospace Research Continued 想要覆盖以下文件……）：直接点击「Yes」。应该没问题。

## 关于安装其他 Mod 的简短说明
快速安装对几乎所有玩家来说都足够。我们建议只有在你已经玩过默认配置、并且明确觉得它们有所不足时，才安装[额外 Mod](https://github.com/KSP-RO/RP-1/wiki/Extra-Mods-to-Consider)。就目前而言，请假定：所有未明确标注兼容 RSS/RO/RP-1 的 Mod 都不兼容！

## §4：首次启动 KSP

1. CKAN 安装完成后，启动 KSP。
2. KSP 的首次启动会花费很长时间，并且会看起来卡住几次，尤其是当进度条显示「Loading Expansions」时。这是正常现象；首次启动涉及为新行星创建缓存版本以及各种其他首次任务，同时 ModuleManager 也会为所有配置更改创建缓存副本。
3. 如果你无法通过点击关闭视差（parallax）警告，请尝试按 ESC。
4. 进入主菜单后，就可以按你的喜好配置各项设置了。

## §5：已知问题
**本列表包含社区报告的 bug 和问题。如果你发现 bug/问题，欢迎编辑本节。**

* [EVE 不会像主菜单中显示的那样在地球上方加载云层。](https://github.com/KSP-RO/RP-1/wiki/New-FAQs#why-does-earth-have-no-atmosphere-in-the-main-menu-screen) 这是正常且预期的情况。
* 如果你的游戏在加载主菜单之前卡住，请给它一些时间。如果持续超过几分钟，就关闭游戏并重新启动。
* 如果你使用的是 Linux 安装，必须从本地游戏目录启动游戏，否则游戏会读取错误的物理文件（导致程序化机翼在发射台上过热等问题）（从 CKAN 启动对我来说一直没问题，这还是一个待解决的问题吗？）
* Persistent Thrust Mod 可能导致某些发动机不产生任何推力。请避免使用它。

## §6：后续步骤

恭喜，你已经装好了。接下来你应该做这些：

1. 向上滚动，找到 wiki 侧边栏。「**Getting Started**」一节包含大量帮助和说明信息。
2. 继续阅读下面 RP-1 教程的下一章，如果你是第一次游玩，尤其如此。

[主页](https://github.com/KSP-RO/RP-1/wiki/Early-Career-Tutorial) -- [下一章](https://github.com/KSP-RO/RP-1/wiki/New-RP‐1-Career-Settings)
