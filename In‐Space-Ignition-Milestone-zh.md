**[English](In‐Space-Ignition-Milestone)** ｜ **中文** ｜ [中文目录](zh-index)

[上一章](https://github.com/KSP-RO/RP-1/wiki/In%E2%80%90Space-Attitude-Control-Milestone) -- [主页面](https://github.com/KSP-RO/RP-1/wiki/Early-Career-Tutorial) -- [下一章](https://github.com/KSP-RO/RP-1/wiki/Early-Light-Orbital-Rocket-Tutorial-(P&LC))

# 引言
Demonstrate Engine Ignition In Space 合同将是你航天项目在开发轨道飞行方面的第二次尝试，也是你生涯中的一个重要里程碑。设计这枚火箭需要真空姿态控制与推进剂沉底设计方面的知识，也是你自主设计轨道火箭的第二步！从技术上说，这枚火箭比上一章的制导火箭略微先进，因为它使用了更好的发动机配置。完成这份合同后，你就可以迈向真正的轨道飞行了。

## 目录

* 1: [合同要求](#1合同要求)
* 2: [创建上面级](#2创建上面级)
* 3: [升级下面级](#3升级下面级)
* 4: [运行模拟](#4运行模拟)
* 5: [完成合同](#5完成合同)
* 6: [下一步](#6下一步)

## 1：合同要求

<img alt="图片" src="https://github.com/user-attachments/assets/4ecb6a5a-565e-4e28-80e8-c03a924001b8" />

这份合同的要求与 In-Space Attitude Control 里程碑非常相似，但有两处重要区别：
1. 你只需保持主动航电控制，直到高度达到 140km。
2. 在完成姿态控制练习后，你需要在保持特定姿态的同时执行一次至少 2500 m/s 的燃烧，但没有滚转要求。
3. 你现在需要达到至少 1200 km 的下靶场距离。

综合这些要求可知：姿态控制练习阶段需要制导，但燃烧可以用无制导的自旋稳定级来完成，只要它保持特定的俯仰角和航向。

为了用一枚合理的火箭达成这些目标，除了上一教程所需的节点外，还需要早期火箭技术（Early Rocketry）与早期追踪系统（Early Tracking Systems）科技节点，图中以橙色标出：

<img alt="图片" src="https://github.com/user-attachments/assets/49ab4bfb-95a6-46b3-a73e-8d5f06be8dc9" />


## 2：创建上面级

创建执行太空点火的那一级很简单。你需要一个科学核心，将其设为 Post-War Avionics、EC 为 300 kJ，一个 HP Al Fuselage Conventional Structure 程序化贮箱，以及一台选好 XASR-2 配置的 Aerobee。与使用氮气增压的 XASR-1 相比，XASR-2 使用氦气增压，是 Aerobee 效率最高的配置。如果你完全按照本教程操作，现在这一级会有 2507 m/s 的 Δv。配置细节见这张截图：

<img alt="图片" src="https://github.com/user-attachments/assets/c8a8b3fc-ada5-4c97-857e-5ae158aee8ab" />

现在你需要想办法把这一级送入太空。为此，你可以使用上一章设计的火箭，不过它需要做几处修改。从现在起，本教程假设你已将那枚火箭的航电单元设为它的根部件。首先，打开飞行器载入菜单，选择你之前的设计，然后点击载入界面底部的「Merge」按钮：

<img alt="图片" src="https://github.com/user-attachments/assets/f0f88256-6aed-44c9-8652-8670e858fbfe" />

载入之前的设计后，从部件列表里随便取一个你喜欢的分离器，装到你刚做好的上面级底部，让它正好套在 Aerobee 周围：

<img alt="图片" src="https://github.com/user-attachments/assets/e4fb1cd3-935a-41de-949d-1fa5a90cdebf" />

接着把你之前的设计接到这个分离器底部，把它的头锥直径调整到与分离器相同，再给它一个你喜欢的有趣外形。稍后还会回到这个航电单元，重新配置它的可控质量（Controllable mass）。

<img alt="图片" src="https://github.com/user-attachments/assets/2f678c55-65eb-4a59-897c-2d0ee526574d" />

最后，选中 RCS Blocks，把它们切换为 HTP（High Test Peroxide，高浓度过氧化氢）。暂时拆下第一级，点击藏在级间段里的贮箱上的 Remove All Tanks 按钮，然后为 RCS 加注 HTP+Helium 混合液。由于 HTP 作为反作用控制燃料比氦气、氮气、乃至之后才解锁的一氧化二氮都高效得多，现在只需要一个贮箱的量。如果到目前为止一切顺利，你应该能在 MJ Delta-V Stats 窗口中看到 32 m/s 的 RCS Δv。别忘了把第一级装回去。

<img alt="图片" src="https://github.com/user-attachments/assets/1dfd9361-9990-4ad1-8e57-b85bdac8061a" />


## 3：升级下面级

与之前的火箭相比，这个新上面级重得多。为了把它托到足够高、足够远，你需要更强的第一级。为此你可以在 RD-100 上使用 RD-101 配置。在 Engine Configuration 界面中切换配置，别忘了更换其贮箱中的燃料混合液。

<img alt="图片" src="https://github.com/user-attachments/assets/4823bcaa-5a27-4d3c-afda-222f4f6a4901" />

RD-101 的推力比之前的 RD-100 配置高 33%，耗油也更多。你需要调整贮箱尺寸，让它装得下这些额外的燃料。如果只把贮箱加长，就需要一座非常高大且昂贵的发射场。与其为这样昂贵的发射场改装付费，不如把贮箱直径增大到 1.7330m，并选择 4:3-Short 头锥。把贮箱长度改为 7m。

<img alt="图片" src="https://github.com/user-attachments/assets/fb6d1e3b-ad10-4e01-b008-287b9fce277d" />


注意到火箭现在已接近 18 吨了吗？这时你要回到近地航电单元，把它的可控质量提高到 18 吨。务必点击「Apply (preserve dimensions)」按钮，这样它的外形不会改变。

<img alt="图片" src="https://github.com/user-attachments/assets/bcbe5b07-1b66-45cc-af9b-f519c6bb6ef1" />

## 4：运行模拟

运行模拟前，确认分级设置正确。在第 3 级中应有 RD-101。在第 2 级中应有发射夹钳。在第 1 级中应有 RCS 以及它所连接的分离器。在第 0 级中应有 Aerobee 及其分离器。

<img width="65" height="327" alt="图片" src="https://github.com/user-attachments/assets/3f2f567e-97ac-4864-a4dd-a3237a3df1f6" />

确认这些并保存设计后，进入模拟。由于上升段与姿态控制部分的流程与上一教程相同，这里不再赘述，但要注意姿态本身是不同的。供参考，在发射台上你的设置应如下所示：

<img alt="图片" src="https://github.com/user-attachments/assets/e20e6015-68bf-4573-b90e-d87fbf02e854" />

完成姿态控制练习后，你应接近远地点。用 Smart A.S.S. 指向 HDG 90 和 PIT 0，并按住 Q 或 E 键开始滚转。持续按住你选择的滚转键，直到滚转速率达到约每秒 0.33 转。最后，你需要为上面级沉底推进剂。加大油门（用这种方式沉底推进剂需要在 utilities 中启用 Use RCS to ullage 设置），当 Aerobee 的 PAW 显示 Propellant: Very Stable (100%) 时分级。

<img alt="图片" src="https://github.com/user-attachments/assets/11537564-057c-4bee-b93a-bfe689b135ad" />

如果一切顺利，你的末级会平稳滚转，并在燃烧这 2500 m/s 的 Δv 时几乎没有进动。你应能达到约 1500 km 的下靶场距离。做到这一点，你就完成了这份合同的所有要求。

<img alt="图片" src="https://github.com/user-attachments/assets/ec63f2ef-687e-4c70-bd59-92cf84b6f785" />


## 5：完成合同

现在剩下的就是真正把火箭造出来！由于你的新发动机使用新燃料 Ethanol90，而且超出了你 15 吨的发射台重量限制，你需要改装你的发射场。如果你一直跟着教程走，这次改装应耗时七天，花费 1844 资金。在 Integration Info 窗口中选中你的发射场，点击 Modify，然后在弹出的 Modify Launch Complex 窗口中再次点击 Modify。改装完成后，把你的火箭加入该发射场的建造队列，等它建造完成并推出后，就真正执行这次任务！

<img alt="图片" src="https://github.com/user-attachments/assets/14fad04d-8c55-4f2d-be2d-a2a107df1d14" />


## 6：下一步

既然你已经知道如何在太空中调整火箭级的朝向并点火，现在该完成 Early Rocket Development 项目了。只有当你还有想为了获取信心而完成的特定可选合同时，才值得让这个项目多保留一段时间。否则你就该走进行政楼：如果你想造只有一台第一级发动机的火箭，就转向 Early Satellites (Light)；如果你想造有多台第一级发动机的火箭，就选 Early Satellites (Heavy)。下一章将介绍如何为 Early Satellites (Light) 项目建造一枚全制导的两级火箭。当然，你也可以运用在这里学到的无制导燃烧理论，设计更轻的东西。

[上一章](https://github.com/KSP-RO/RP-1/wiki/In%E2%80%90Space-Attitude-Control-Milestone) -- [主页面](https://github.com/KSP-RO/RP-1/wiki/Early-Career-Tutorial) -- [下一章](https://github.com/KSP-RO/RP-1/wiki/Early-Light-Orbital-Rocket-Tutorial-(P&LC))
