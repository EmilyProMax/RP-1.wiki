**[English](RO-&-RP-1-Installation-for-1.10.1)** ｜ **中文** ｜ [中文目录](zh-index)

> [!WARNING]
> 本安装指南已过时，不适用于当前版本的 KSP。请参阅 https://github.com/KSP-RO/RP-1/wiki/Installation。

欢迎阅读在 KSP 1.10.1 上安装 RSS、RO 与 RP-1 的安装说明。

本指南将带你一步步建立一份全新的 KSP 1.10.1 安装（必要时进行降级），并安装 RO/RP-1 这一系列 Mod。

_注意：本指南针对 **KSP 1.10.1**。如果你使用的是更新版本的 KSP，本文会带你完成降级。但如果你想安装到更早的版本，则需要另一份指南。_

RSS/RO/RP-1 复杂而脆弱，但安装从未如此简单。因此我们提供了这份快速指南。它非常简短，所以 __请仔细阅读并遵循这份详细指南的每一个字。__ 如果你需要的是一份面向高级、定制化安装的指南，或者你不想要生涯模式支持，[参见此处](RO-&-RP-1-Advanced-Install-for-1.10.1-zh)。

不严格照本指南执行会弄坏东西，并让你非常沮丧。遵循本指南也是寻求支持的前提条件。

### 目录

**免责声明：[已知问题](#disclaimer-known-issues)**

**1. [准备全新安装](#1-preparing-for-Installation)**

**2. [主体安装](#2-main-installation)**

**3. [首次启动 KSP](#3-first-launch-of-ksp)**

**4. [后续步骤](#4-next-steps)**

## 免责声明：已知问题
_注意：这些是你严格照本指南操作时会遇到的问题。它们大多无害。_

* EVE 不会像主菜单中显示的那样在地球上空加载云层。这是正常且符合预期的。
* 如果你的游戏在加载主菜单之前就卡死，请给它一些时间。如果持续超过几分钟，直接关闭并重新启动即可。
* 如果你的安装位于 Linux 上，必须从本地游戏目录启动游戏，否则游戏会读取错误的物理文件（导致程序化机翼在发射台上过热以及其他问题）
* Persistent Thrust 这个 Mod 可能导致某些发动机完全不产生推力。请避免使用它。
* KER 可能导致飞行场景中随机崩溃。这通常伴随着 `RCS exceeded loop count` 的日志刷屏。

## §1：为安装做准备

1. 安装一份全新的 KSP 1.10.1 副本。不要试图在你旧的、已装 Mod 的 KSP 之上安装。
    * 即使你已有 KSP 1.12，仍可安装 KSP 1.10.1。方法如下：
      - 如果你的 KSP 来自 Steam，需要先备份当前安装（KSP 的整个文件夹可以复制到任意位置作为备份）。备份完成后，通过 Steam 完全卸载 KSP（使所有装了 Mod 的文件都被移除），然后重新安装。在 KSP 重新安装的过程中，在 Steam 库中找到它并进入其「Properties」页面（右键点击 KSP 条目）。转到「Betas」选项卡，点击下拉菜单。在下拉菜单中选择 KSP 1.10.1。
      - 如果你的 KSP 来自 Kerbal Store，登录你的商店账户，进入你购买 KSP 的条目。向下滚动到「More Downloads」并点击「Legacy Versions」，然后下载对应的安装程序并运行。这样你就得到了全新的 1.10.1 安装。_注意：保留一份安装程序的本地副本很有用，这样你可以再次运行它，快速轻松地获得一份新的、干净的 KSP 副本。_
    * **注意**：无论你是否需要降级，如果这是 Steam 管理的副本，请重命名或移动游戏目录（位于 `Steam/steamapps/common/`），使 Steam 无法找到你已装 Mod 的安装，也就不会尝试覆盖或改动它。确保目录名中不要使用特殊符号（例如 `+`），因为它们可能导致各种难以诊断的问题。

2. 安装 [CKAN](https://github.com/KSP-CKAN/CKAN/releases)，并让它指向你新建的 KSP 1.10.1 安装。
    * 如果你不知道如何安装或使用 CKAN，请阅读 [CKAN 101](CKAN-101-zh)。
    * **注意**：CKAN 不会覆盖你手动安装或修改过的 Mod 文件夹。除非你已经清楚自己在做什么，否则请确保你的 `GameData` 文件夹中只有 `Squad` 文件夹。（RO/RP-1 尚不支持 DLC，因此把 SquadExpansions 文件夹留在那里是安全的，但你也可以此时将其删除。）

## §2：主体安装

1. 在 CKAN 中搜索并选择 **Realistic Progression One (RP-1) Express Install**。
 * 如果没有可勾选的复选框，请进入左上角的「Settings」，点击「Compatible KSP versions」。勾选 1.8 与 1.9 版本的复选框。_不要勾选任何其他复选框。_
2. 点击绿色的「Apply changes」按钮，切换到「Changeset」选项卡。
3. 再次点击「Apply」以确认。
4. 你会看到一组「Recommended」Mod。这些是我们推荐与 RO/RP-1 一同安装的 Mod，因此它们默认处于选中状态。不过，你也可以取消选择任何你不想安装的 Mod，但我们鼓励你保持默认值。完成后点击「Continue」。
6. 你会看到图形级别的选项。请根据你电脑的性能水平与内存来选择。除最慢的电脑或内存不足 8GB 的电脑之外，Medium 都应当可以胜任。如果你的内存为 16GB 或更多，且 CPU 与 GPU 速度尚可，请选择 High。再次点击「Continue」，所有 Mod 就会开始下载并安装。**注意**：这需要一些时间，尤其是选择 High-Res 时，涉及数 GB 的下载量。

## §3：首次启动 KSP

1. CKAN 安装完成后，启动 KSP。
2. 首次启动 KSP 会花很长时间，并且会若干次看起来像卡死，尤其是当进度条显示 Loading Expansions 的时候。这是正常的；首次启动需要为新行星创建缓存版本，还要完成各种其他首次任务，同时 Module Manager 会为所有配置改动创建一份缓存副本。
3. 一旦进入主菜单，就按你的喜好设置各项设置。最后，创建一个用于测试的沙盒存档，四处点一点，确认一切正常。如果一切正常，请退出 KSP，以便缓存被保留。安装完成！

## §4：后续步骤

恭喜，你已经完成了。接下来你应该做这些事：

1. 如果你在玩 RP-1，请继续阅读[新生涯设置](New-Career-Settings-zh)。
2. 不妨看看关于你这套新安装的[一些思考](Proper-Care-and-Feeding-of-Your-Install-zh)。
3. 最后，向上滚动并找到 wiki 侧边栏。「**Getting Started**」一节包含大量用于求助与指导的信息。
4. 如果你是第一次玩 RP-1，请阅读[教程](https://github.com/KSP-RO/RP-0/wiki/First-Rocket-&-Early-Career-Tutorial)和[常见问题](https://github.com/KSP-RO/RP-0/wiki/New-FAQs)。
