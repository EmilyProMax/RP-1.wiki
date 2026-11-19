**[English](Using-Different-LCs-at-the-Cape)** ｜ **中文** ｜ [中文目录](zh-index)

# 注意：本页假设你已安装 CanaveralPads mod。如果没有安装，这些额外的发射场就不会出现。

默认情况下，你在卡纳维拉尔角发射火箭时，使用的是 KSC 的发射台。那么，我们在上升途中看到的那些其他发射场呢？能用上 1958 年水星计划（Project Mercury）用过的那座 LC、甚至 1950 年发射 Bumper 7 与 8（V2/WAC-Corporal）的那座 LC，岂不是很酷？

你可以在 VAB 里使用 Kerbal Konstructs 按钮做到这一点。<img src="https://i.imgur.com/6eMYehG.jpeg" height="30"/>

在 KSC 视图里看到的那个 KK 按钮并不是你要的这个。那是基地管理器（Base Manager），你可以在那里修理建筑、查看你存放了哪些飞行器。你要找的按钮在 VAB 里。

在继续之前，先说说 RO/RP1 的发射场与 KK 的发射场有什么区别。
- [你必须为你的火箭建造一个合适的 RO/RP1 发射场](https://github.com/KSP-RO/RP-1/wiki/Managing-A-Space-Program)
- KK 的发射场（在 KK 里称作基地）只是一个地点，你把 RO/RP1 发射场分配到它上面
- 无论多大，你都可以把任意 RO/RP1 发射场分配到任意 KK 发射场

下图标出了历史与现役发射场的位置。在 KSP RO/RP1 里，它们在卡纳维拉尔角被忠实还原。如果你想玩一段历史生涯（或者只是喜欢卡纳维拉尔角），想从与当年同行相同的发射场/发射台发射，那就做点功课，查清哪些站点用于哪些发射。一份粗略的发射及其对应发射台的清单可以在 Wikipedia 上找到（链接如下），但别把里面的信息太当真。话说回来，从哪里发射其实无所谓，只要看着帅就行。

[卡纳维拉尔角与梅里特岛发射工位列表](https://en.wikipedia.org/wiki/List_of_Cape_Canaveral_and_Merritt_Island_launch_sites)

![image](https://upload.wikimedia.org/wikipedia/commons/thumb/0/04/Canaveral.png/960px-Canaveral.png)

在 VAB 里按下 KK 按钮，会弹出两个窗口。**基地管理器**窗口给出的是**发射地点选择器（Launchsite Selector）**中所选站点的明细。你可以在这里 1) 打开基地，2) 关闭基地，并把显示的基地设为发射地点。

上面描述里的 _Base_ 一词，多半是因为用 KK 你其实可以搭建一个 3D 版的发射场，但那超出了本文的范围。在这里，我们就假定 _Base_ 指的是卡纳维拉尔角的某个发射场。

除了控制某座发射场的开启/关闭状态，这个窗口还会提供你在该发射场每次发射的发射统计和日志。

另外，把基地设为发射地点，与把基地分配给你建造的 RO/RP1 发射场是两回事。当你用按钮把它设为发射地点时，你的模拟（Simulations）就会从这里发射。

把它设为默认之后，在你还没有为发射场分配基地时，默认就会从这个基地发射。

一开始会非常令人困惑，而且会有很多次，你把飞行器推出机库、按下发射，才发现自己设错了基地，或者是从默认基地发射的。

在**发射地点选择器**窗口里，你会看到一列发射场。把菜单滚到最底下，唯一处于开启状态（亮绿灯）的站点名叫 *KSC LaunchPad*。

这个窗口顶部有一些可以随便调的过滤器。我在过滤器上一律保持默认。

![image](https://i.imgur.com/p2D8K3r.jpeg)![image](https://i.imgur.com/Uvum24X.jpeg)

发射场建好之后，假设你想用卡纳维拉尔角的 LC-5。并且你希望 LC-5 既是你进行模拟的基地，也是默认基地。

把发射地点选择器滚到 LC-5 并点击按钮。基地管理器窗口会切换到 LC-5。点击 *Open Base for 0 funds*。之后点击 *Set as Launchsite*。最后回到发射地点选择器窗口，按下 *Set as Default*。顺便说一句，我喜欢把 KSC LaunchPad 关掉，因为我永远用不上它。

砰！成了。差不多吧。

如果跳过这一步，就会有很多次让人抓狂的发射——问题就出在这里。你现在必须把那个基地分配给你刚建好的发射场。

在航天中心管理窗口里，点击 _Integration_ 按钮。

在该窗口底部按下 _Location_ 按钮。这会打开一个窗口，你可以在其中选择刚开启的基地。

![image](https://i.imgur.com/d15QuC6.jpeg)![image](https://i.imgur.com/JEuxZgz.jpeg)

现在你就大功告成了。不过等你想再开启另一个基地并给它分配发射场时，还得再来一遍。

你也可以点击某个飞行器左侧的「*」按钮，然后点「Select LaunchSite」，把该飞行器分配到某个发射场。这是为在机库（Hangar）里建造的飞行器选择发射地点的唯一办法。

![image](https://github.com/user-attachments/assets/efac4b28-bd47-4038-8957-47f79e901fdb)


$\color{#FF0000}{WARNING}$
不要给名为 KSC2 的基地分配发射场。或者也可以试试…… FAFI。
