**[English](In‐Space-Attitude-Control-Milestone)** ｜ **中文** ｜ [中文目录](zh-index)

[上一章](https://github.com/KSP-RO/RP-1/wiki/Upgrading-Sounding-Rockets) -- [主页面](https://github.com/KSP-RO/RP-1/wiki/Early-Career-Tutorial) -- [下一章](https://github.com/KSP-RO/RP-1/wiki/In%E2%80%90Space-Ignition-Milestone)

# 引言

Demonstrate Attitude Control In Space 合同将是你航天项目首次涉足轨道飞行，也是你生涯中的一个重要里程碑。设计这枚火箭需要真空姿态控制设计方面的知识，也是你自主设计轨道火箭的第一步！从技术上说，这枚火箭比上一章的探空火箭略微先进一些，但主要还是一个设计上的挑战。希望你在等待科技研发的这段时间里已经完成了一些合同、度过了一段时间并积累了资源；空等太久从来都不是好事。你几乎应该总是在造火箭、完成合同，或者至少是在获取科学点；毕竟员工可不是来闲坐发呆的！如果你没有做到，那也没关系；最优玩法固然不错，但玩得开心更重要。

## 目录

* 1: [合同要求](#1合同要求)
* 2: [创建上面级](#2创建上面级)
* 3: [创建下面级](#3创建下面级)
* 4: [运行模拟](#4运行模拟)
* 5: [完成合同](#5完成合同)
* 6: [下一步](#6下一步)

## 1：合同要求

<img alt="图片" src="https://github.com/user-attachments/assets/e54ed7d7-04be-48d4-ba49-dde4b68280ea" />

这份合同的要求相当复杂，主要有四点：
1. 在整段飞行中的任何时刻都不要失去控制。你必须始终有足够的航电控制吨位处于启用状态。
2. 在太空中不得执行任何形式的燃烧，一旦燃烧这份合同就无法完成。
3. 你必须在太空中具备姿态控制能力，并分别保持三个不同的姿态各二十秒。
4. 飞行结束时，你的下靶场距离必须至少达到 800km。

为了用一枚合理的火箭达成这些目标，需要「战后火箭测试」（Post-War Rocketry Testing）与「战后材料科学」（Post-War Materials Science）这两个科技节点：

<img alt="图片" src="https://github.com/user-attachments/assets/f6077c31-81e2-4cd1-ac3e-37ca94af87e2" />

## 2：创建上面级

对于上面级，你主要关注的是上升段气动，以及在太空中实现姿态控制。

先参照下图配置你的航电：

<img alt="图片" src="https://github.com/user-attachments/assets/35455ca8-30dd-4136-85c3-010d3aeb1531" />

这一配置能确保火箭拥有足够的控制吨位，电池也足以让飞行途中不会断电。

接下来需要实现姿态控制，这时就轮到反作用控制系统（RCS）登场了。进入「Command & Control」选项卡，选择这个 RCS 模块：

<img alt="图片" src="https://github.com/user-attachments/assets/bbce4249-1a98-43f8-b6af-d0f7accf90e6" />

我们还需要从「Coupling」类别中取一个 Hollow Interstage，并从「Fuel Tanks」类别中再取一个 Another Modular Radial Tank。首先，把 Hollow Interstage 接到航电单元底部，启用其交叉供给（crossfeed），关闭顶部分级（如果配置正确，按钮会显示「Enable Top Staging」），并启用底部分级。其次，沿径向对称在它上面安装四个 RCS 模块。第三，同样沿径向对称在级间段内部放四个 Another Modular Tank，并按需要调整尺寸。最后，把 RCS Blocks 配置为使用氦气，把你刚放好的储罐切换为 HP Al Fuselage，并给它们加注氦气。需要时用移动工具（快捷键 2）把各部分移到正确位置。完成后的级间段应该大致像这样：

<img alt="图片" src="https://github.com/user-attachments/assets/02c4ac9b-0059-4213-bdb6-a47ddac21754" />

## 3：创建下面级

创建下面级并不复杂。把一个 Modular Tank 接到级间段底部，给它装上 Shroud (XL) 安装座，把一台 RD-100 装进这个罩壳内，再用移动工具把它上移，直到模型顶部的 HTP 储罐正好嵌进 Modular Tank 内，而燃烧室仍留在安装座内：

<img alt="图片" src="https://github.com/user-attachments/assets/8c6144ce-7e30-469e-9c7f-f30b42d74462" />

最后，加几片尾翼以提高气动稳定性。完成后的火箭、分级与 Delta-V 数据应该像这样：

<img alt="图片" src="https://github.com/user-attachments/assets/2eb840bf-acde-4538-b3f5-9a3873755a84" />

## 4：运行模拟

火箭设计完成，现在可以开始模拟了。上升段不需要你手动驾驶，只需在 MechJeb 的上升制导（Ascent Guidance）中选用 Classic Ascent Profile，并按下面的设置配置上升路径编辑器（Ascent Path Editor）：

<img alt="图片" src="https://github.com/user-attachments/assets/9e74be89-c98a-48be-a545-1a51fbf04ff3" />

这里的「Stop Autostaging at stage #1」尤其重要，这样你就不会在准备好进行姿态控制练习之前意外与第一级分离。

准备好起飞后，点击上升制导界面中的 Engage autopilot，然后按下空格键。发动机熄火后，点击上升制导界面中的 Disengage autopilot，把油门完全收到零，并等待高度达到 100km。火箭在上升进入太空的过程中可能会翻滚，这不成问题。

<img alt="图片" src="https://github.com/user-attachments/assets/02767f7b-0e30-4301-affd-bb4a08c041d2" />

高度超过 100km 后，大气基本已经抓不住你了。执行分级，与第一级分离，并开启 RCS。此外，打开 MechJeb 的 Surface Info 与 Smart A.S.S. 菜单，它们对达成合同要求的姿态大有帮助。

合同要求你保持的第一个姿态是俯仰 0 度、航向 90 度、滚转 0 度：

<img alt="图片" src="https://github.com/user-attachments/assets/d55dff3d-32c9-4076-b143-eaf2d49b63d9" />

要做到这一点，进入 Smart A.S.S. 的 SURF 选项卡，在选项卡中选择 SURF 按钮，把 HDG（Heading，航向）设为 90、PIT（Pitch，俯仰）设为 0、ROL（Roll，滚转）设为 0。注意勾选 ROL 的复选框，因为它默认是关闭的。配置好姿态后，点击 EXECUTE。

<img alt="图片" src="https://github.com/user-attachments/assets/ae79dd9e-b7b8-4c17-8987-f8b0ce2dd2ce" />

现在你应该能看到 RCS 喷气工作，上面级转向所需姿态。

<img alt="图片" src="https://github.com/user-attachments/assets/5ca8e482-fb15-4634-a011-c2418edd0852" />

注意合同窗口中的 20 秒计时器。计时完成后，在合同窗口中读取新的所需姿态。在 Smart A.S.S. 中输入 HDG 0、PIT 0、ROL 0，再次点击 EXECUTE。此时你会向左偏航，最终指向北方。保持这个姿态 20 秒后，从合同中读取最后一个姿态，输入 Smart A.S.S.，再点击 EXECUTE。你最终会以 45 度俯仰指向南方。

<img alt="图片" src="https://github.com/user-attachments/assets/e0fd8db7-d21b-443a-abe5-15afd14634cd" />

接下来只剩盯着下靶场距离读数，等它达到 800km。请记住，「Do not expend more than 10 m/s of dV whilst above 100km」这一参数只有在你遵守该要求、并且重新落回 100km 以下后才会完成。

如果一切按预期进行，你的最终下靶场距离约为 820 km，可在 MechJeb 的 Ascent Stats 窗口中看到；你也能在合同窗口中看到合同已经完成。现在你就可以建造并飞行真正的任务了。

<img alt="图片" src="https://github.com/user-attachments/assets/d65383a9-80b7-41dc-90ac-0b1ddf52ab6a" />

## 5：完成合同

如果你之前没有建造过 15t 重量级的 LC，现在就建一个。在 Integration Info 窗口中点击 New LC 按钮，然后按你的火箭配置这个 LC。

<img alt="图片" src="https://github.com/user-attachments/assets/254de34b-52f5-4879-9a82-5b63bd6613ac" />

如果你已经建过尺寸相近的 LC，就在 Integration Info 窗口中选中该 LC，点击 Integration Info 窗口中的 Modify 按钮，然后在 Modify Launch Complex 窗口中点击 Modify 按钮。这样就能让这个 LC 具备建造并发射你新设计的能力。

<img alt="图片" src="https://github.com/user-attachments/assets/87b75ba1-4ede-4c72-a031-f9e65bda364e" />

建造或改造 LC 都需要时间。改造比新建更快，但两者都要提前规划。执行 LC 建造或改造的好时机，是在你的火箭所需科技仍在研发的时候。

## 6：下一步

接下来的合同是太空点火里程碑（In-Space Ignition Milestone）和 First Advanced Biological Suborbital Experiment 合同。前者是一系列太空姿态控制（In-Space Attitude Control）合同，包含类似的姿态控制练习，但在姿态部分之后还有一次 2500 m/s 的燃烧。这份合同将在下一教程中介绍，因为它对能力的要求明显提高了一个档次。First Advanced Biological Suborbital Experiment 合同相当简单；只要用先进的生物舱和若干探空载荷飞得足够快即可。由于它相当简单，本教程不再介绍。

那么，恭喜！你刚刚迈出了通往轨道火箭的第一步。这是你将完成的头几个困难合同之一，希望它已经让你为太空中的机动做好了准备。下一章将介绍如何建造一枚两级火箭，并执行一次无制导的太空燃烧。

[上一章](https://github.com/KSP-RO/RP-1/wiki/Upgrading-Sounding-Rockets) -- [主页面](https://github.com/KSP-RO/RP-1/wiki/Early-Career-Tutorial) -- [下一章](https://github.com/KSP-RO/RP-1/wiki/In%E2%80%90Space-Ignition-Milestone)
