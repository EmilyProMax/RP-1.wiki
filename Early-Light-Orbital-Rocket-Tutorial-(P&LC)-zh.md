**[English](Early-Light-Orbital-Rocket-Tutorial-(P&LC))** ｜ **中文** ｜ [中文目录](zh-index)

[上一章](https://github.com/KSP-RO/RP-1/wiki/In%E2%80%90Space-Ignition-Milestone) -- [主页](https://github.com/KSP-RO/RP-1/wiki/Early-Career-Tutorial) -- [下一章](https://github.com/KSP-RO/RP-1/wiki/First-Lunar-Impactor-Contract)

_注意：本教程针对 RP-1 P&LC 3.21 编写，基于 https://github.com/KSP-RO/RP-1/wiki/Early-Orbital-Rocket-Tutorial_

## 简介

在完成探空火箭的研发之后，下一个重要步骤就是把卫星送入轨道。为了演示达成这一重要里程碑的一种做法，本教程将向你展示如何建造一枚适用于 `Early Satellites (Light)` 项目的早期入轨火箭。请注意，这只是 RP-1 生涯模式中推进的一种方式，通往成功的道路有很多！

![image](https://github.com/user-attachments/assets/4509eeb9-06b1-480c-bcb1-90b91ab3b9bc)

_图 1 - 完工后的火箭。_

这将是一枚两级火箭，上面级使用 XLR35-RM-1，下面级使用 LR79。XLR35-RM-1 是 XLR-11 的升级配置，在 **Early Rocketry** 节点解锁。与基准的 XLR11-RM-3 配置相比，XLR35-RM-1 增加了万向节（gimbal）摆动能力和涡轮泵，不必再使用高压燃料贮箱，从而减轻了重量。LR79 在 **1956-57 Orbital Rocketry** 科技节点解锁。这枚火箭还将使用**等栅格（isogrid）燃料贮箱**，与早期传统的（独立结构）燃料贮箱相比，它们更轻、容量更大。完工后的火箭质量约为 53 吨，其发射场大约需要 150 天建造。务必及时建好你的发射场，以赶上首次入轨发射尝试。

![image](https://github.com/user-attachments/assets/d552a6a5-3f9d-4a71-98d6-90abb44f601b)

_图 2 - 发射场的成本。_


## 载荷

![image](https://github.com/user-attachments/assets/4210522b-e7da-42e7-bbd2-253eb8547e19)

_图 3 - 载荷。_

让我们自上而下设计这枚火箭。就本教程而言，我们要把一个 260kg 的质量模拟器送入 180x180km、倾角 28.5 度的轨道。这个载荷也必须是你的根部件。你尽可以按具体任务的需要定制自己的卫星，比如加装天线、太阳能板，或者放不进探测器核心的实验设备。

## 分离器与整流罩

![image](https://github.com/user-attachments/assets/f52c26df-2f6c-40fe-bcbf-e5a2b536bae7)

_图 4 - 载荷分离器与整流罩。_

接下来，我们要添加一个分离器、整流罩底座和两片整流罩。使用独立的分离器可以为我们节省大量质量。启用分离器时整流罩底座重 69kg，不启用时只有 17kg。相比之下，20cm 的小型分离器仅重 4kg，总共为我们省下 48kg，这些质量现在都可以变成载荷！

![image](https://github.com/user-attachments/assets/fd851660-f937-4646-9b71-d1a0858379e2)
![image](https://github.com/user-attachments/assets/44edb3fb-0dc3-4e6b-b8ce-db3aca7d7ad5)

_图 5 - 分离器带来的质量节省。_

这枚火箭的载荷整流罩采用 1.2m 直径。这样做的原因有几个，其中之一是可以复用你已有的 1.25m 工装——如果你飞过 X-plane，就肯定已经有了这套工装。直径工装有上下 4% 的余量，也就是说 1.25m 的工装可以覆盖 1.2m（0.96\*1.25）到 1.3m（1.04\*1.25）之间的任何直径。此外，我们还要对程序化整流罩（Procedural Fairing）的设置做一些调整。请确保你已经在研发中心的 **Early Materials Science** 节点购买了 **Aluminum Fairings and Stringers** 升级，这能让你把整流罩质量从 46kg 降到 34kg。在早期火箭上，每一 kg 都很重要！除了减重，整流罩还采用了自定义的尖头外形。你尽可以尝试自己的外形，观察其空气动力学与美观效果。

![image](https://github.com/user-attachments/assets/4a4aaf65-285c-478b-af33-6c6eac248636)

_图 6 - 整流罩减重升级。_

## 上面级

![image](https://github.com/user-attachments/assets/2a635aa0-b70c-48bc-ad91-a22a3461a2ca)
_图 7 - 上面级的配置_

放好整流罩底座和两片整流罩之后，就该装上能真正控制上面级的航电了。在本教程中，所有航电单元都涂成橙色。选择一个程序化航电部件，把它装在整流罩下方，直径调整为 1.2m。把航电配置为 Near-Earth Avionics Prototypes 配置，可控质量设为约 6 吨。添加 2000 kJ 的电池为航电供电，并在 Communication 下把天线改为 TL0 20 dBm VHF 天线。这样可以省下一些成本、质量和电力。

接下来，选择一个 **Modular Tank (Isogrid Structure)** 燃料贮箱，放在航电下方。把直径增大到 1.8m，长度增加到 1.7m。默认利用率为 95%。一定要让这个滑条拉满，以充分利用贮箱的容量。你可能已经注意到 1.2m 和 1.8m 的直径对不上。解决方法是点击 PAW 中的 **Select Nose** 按钮，选择 **3:2-Short** 锥形端。稍微算一下就知道 1.8\*(2/3) = 1.2，正好是我们整流罩的 1.2m。

![image](https://github.com/user-attachments/assets/d7f1a347-bdfd-4929-8b5a-89a0088b86eb)

_图 8 - 锥形端的选择。_

接下来，我们给这一级装上 XLR11 发动机的一种变体，具体是 XLR35-RM-1。把发动机表面附着到燃料贮箱底部，选择移动工具（默认键盘上的 2），确认它处于 **Absolute** 模式且吸附已开启，然后将发动机居中。

https://github.com/user-attachments/assets/56aaa3ab-a0cb-4c23-b273-5b353dc96688

_图 9 - 发动机的摆放。_

确认发动机居中之后（可以用 RCS build aid 检查推力是否偏心），点击 PAW 中的 **Engine    Show GUI** 按钮。会打开一个新菜单，我们在其中选择 XLR35-RM-1 配置。注意把鼠标悬停在发动机配置上时出现的信息屏。它包含别处找不到的宝贵信息，例如 TestedBurnTime=900 这一行。普遍认为让发动机超时燃烧总是坏事。并非如此！有些发动机有 TestedBurnTime 值，这意味着超出额定燃烧时间后其可靠性损失要小得多，对我们这台 XLR35-RM-1 来说额定燃烧时间是三分四十秒。正因如此，我们的 XLR35-RM-1 才能燃烧四分二十五秒，再加上它本身可靠性高，几乎不会带来额外风险。别忘了用 PAW 中的 **Fill: XLR35-RM-1: XLR11** 按钮真正加注燃料。

![image](https://github.com/user-attachments/assets/d691f1bd-dd72-4db7-b045-824ca7a26624)

_图 10 - 发动机的选择。_

要接上下面级，我们需要一个级间段。我们把发动机做成表面附着，就是为了简化这个级间段的安装。从 **Coupling Category** 中选择 **Hollow Interstage**，将其配置为 Saturn 变体、MS-II 核心，直径 1.8m，V.ScaleAdj 为 1.3。把它接到燃料贮箱底部。

![image](https://github.com/user-attachments/assets/3e7358fa-767c-477b-a403-0efe76fe0fb7)

_图 11 - 级间段。_

## 下面级

![image](https://github.com/user-attachments/assets/409d4649-a9e5-4024-98cf-9400649bc010)

_图 12 - 下面级。_

下面级从第二套程序化航电单元开始，使用与上面级相同的 Near-Earth Avionics Prototypes 配置。把可控质量提高到约 60 吨，并给它几百 EC，以免发射过程中断电。禁用天线。你只需要上面级的那一个。

在航电下方再放一个 **Modular Tank (Isogrid Structure)** 燃料贮箱，利用率 95%，采用标准的 Al Gridded Tank 配置。把直径设为 2.7m，贮箱长度增加到 7.6m。然后像上面级那样改用 **3:2-Short Nose**。最后，点击 PAW 中的 **Select Mount** 按钮，选择 **Shroud (XL)** 底座。这个底座能同时改善空气动力学表现和外观。

选择一台 LR79 发动机，放到火箭堆叠的底部。用贮箱的 PAW 加注正确比例的煤油和液氧。注意这台发动机初始为 S-3 配置，其推力和可靠性都不如后续配置。如果你的火箭配置正确，一级燃烧时间为两分五十九秒半，SLT（海平面推力）在 1.16 左右。请注意，由于 LR79 是一台地面点火的发动机，取决于你的 Mechjeb 版本，这些数据只有在装上发射夹具之后才会显示在 **Delta-V Stats** 窗口中，我们会在**收尾**一节做这件事。一旦解锁 1958 Orbital Rocketry 节点，就尽快升级 LR79。第二种配置（「S-3D」）更可靠、更强劲，可以发射更大的载荷，前提是你对火箭做出其他必要的调整（例如加长贮箱）。

为了给下面级收尾，把 LR79 的排气类型设为 Jupiter，并装上 S-3D Vernier Exhaust 以提供滚转控制。

![image](https://github.com/user-attachments/assets/177d3d63-d1c7-4924-8986-74633f5ce37f)

_图 13. 滚转控制微调喷口。_

## 收尾

![image](https://github.com/user-attachments/assets/7257832b-3e4c-4a34-9199-e87b379e2b9b)

_图 14. 发射台上的部件。_

没有发射夹具，我们的发动机无法点火，所以你可以干脆在两侧加几个简单的夹具，也可以用 Modular Launchpad 部件把你的火箭好好装扮一番，如上图所示。

所有部件都放好了，现在该检查分级。把 LR79 和 S-3D Vernier Exhaust 放在第 5 级，所有发射台夹具与部件放在第 4 级，XLR35-RM-1 放在第 3 级，与之对应的分离器放在第 2 级，两片整流罩放在第 1 级，载荷分离器放在第 0 级。把发动机和分离器放在不同级可以让我们实现**热分离（hotstage）**，让 **XLR35-RM-1** 在 **LR79** 烧完之前有时间启动起来。这能改善姿态控制。

![image](https://github.com/user-attachments/assets/d343c5f3-799a-4282-8501-3e53b828ad3b)

_图 15. dV 数据与分级顺序。_

## 准备发射（或模拟）

![image](https://github.com/user-attachments/assets/df00957e-c694-4146-910e-54eb83aa88f7)
_图 16 - 在发射台上，附 MechJeb PVG 设置_

为了测试我们的设计，我们用 **Integration Info** 窗口中的 **Simulate** 按钮进行模拟。这套设计可以使用 MechJeb 2.15+。你可以在截图中的 **Ascent Guidance**、**Ascent Settings** 和 **PVG Settings** 窗口里找到这枚火箭的设置。考虑到这可能是你第一次用 PVG 发射入轨火箭，我简要说明一下重要的设置。在 **Ascent Guidance** 下，重要字段是 **Target Periapsis**、**Target Apoapsis** 和 **Orbit inclination**。我们把 **Target Periapsis** 设为目标轨道高度，把 Target Apoapsis 留为 0，这样就会进行圆化。至于 Orbit inc.，直接点击 **Current** 按钮，将其设为我们发射场的纬度。确保 **Ascent Settings** 和 **PVG settings** 的单选按钮都已勾选。在 **Ascent Settings** 窗口中确认 **Stop autostaging at stage #** 设为 1 或更小，这样 Mechjeb 才能全自动完成所有必要的分级动作。此外，确保勾选 **Support hotstaging** 单选按钮并把提前量设为 1 秒，否则二级将无法在级分离之前启动。在 **PVG Settings** 窗口中，**Last Stage** 是 mechjeb 会点火发动机的最后一级。**Early Shutoff Stage** 是 mechjeb 为了达到 **Ascent Guidance** 窗口中要求的轨道参数而关闭发动机的级。**Booster Pitch start** 和 **Booster Pitch rate** 控制飞行中重力转弯（非 PVG 控制）的那一段。由于我们的 SLT 较低，我们使用 80m/s 的 **Booster Pitch start** 和 0.7 度/秒的 **Booster Pitch rate**，以确保平稳过渡到 PVG 控制飞行——当动压（Q）降到 10kPa 的 **Q Trigger** 以下时即开始。你尽可以摆弄其他设置，观察它们的效果。实验是最好的老师。务必在点击 **Engage Autopilot** 之前配置好你的火箭和 PVG 设置。点击 **Engage Autopilot** 后，你应该会看到约 830 m/s 的富余 dV。其中大部分会因重力损失、转向损失和阻力等外部因素而损耗。配置完成后，分级以开始上升。

如果你在使用 PVG 时遇到问题，例如它把轨道越烧越高或越烧越低，请参阅 [上升入门：你的近地点与你](https://github.com/KSP-RO/RP-1/wiki/A-Primer-on-Ascent:-Your-Periapsis-and-You)。

![image](https://github.com/user-attachments/assets/e1878b26-9f1c-455e-94d6-3cfc62d563c7)
_图 17 - 上升。_

![image](https://github.com/user-attachments/assets/63e256b2-4b82-415f-b103-800174edcf56)
_图 18 - 分级。_

这枚演示火箭发射进入 180x180km、倾角 28.55 度的轨道。如果你要投送真正的载荷，记得把卫星从上面级分离，或者永久关闭剩下的近地航电单元的航电（否则上面级航电会很快耗尽电池），然后就大功告成了！如果你此刻是第一次进入轨道（哪怕只是在模拟中），一定要好好享受这一刻。

![image](https://github.com/user-attachments/assets/300eab9f-4809-4cf4-8a95-b82d5bf2b013)
_图 19 - 轨道上的载荷。_

一旦你摸清了可行的发射剖面，就回到 VAB 设计载荷，以满足你手上的合同要求。如果某些轨道上 dV 略有不足，可以给上面级加装 HTP RCS，再加一个无制导的末级推进级。最后，为所有部件做工装、开始建造 LC，建成之后把几枚火箭放进建造队列。希望真正发射时 RNG 能配合你，让你的发动机一路正常工作到入轨。如果不顺利，记住每一次失败都会增加 DU，从而提高下一枚火箭成功的几率。

## 演进

在你成功把火箭送入轨道、并美美地享受了一会儿成就之后，你可能会想接下来做什么。答案用一个词来说就是「演进」。回到 VAB，开始调整你的火箭设计，看看能如何改进。升级发动机永远是条好路子。把 **XLR35-RM-1** 换成 **1958 Orbital Rocketry** 节点的 **RD-0105**，把 **LR79** 从 **S-3** 配置升级到 **S-3D** 并加长贮箱，能大幅提高你能发射的载荷质量。经过这样升级的火箭应该能把一个带 3400 m/s 或更多 delta V 的无制导载荷送入轨道，足以飞向月球。尝试各种升级，看看这枚火箭能把你的航天项目推进到多远。

这种可演进性正是本教程选用这套设计的原因之一。随着你在科技树上前进，可以做许多细小的调整，因此这套设计是个很好的起点。你会逐渐体会到历史上那些改动的用处，比如加长燃料贮箱、更换发动机、给一级加装固体助推器（SRB），以及增大上面级的直径。

带上你学到的技能与概念，启动你的 RP-1 生涯，去创造属于你自己的历史吧！

###### 如果你花了太久才走到这一步，也不必担心。德国从[亚轨道](https://en.wikipedia.org/wiki/MW_18014)飞行到[轨道](https://en.wikipedia.org/wiki/Isar_Aerospace#Onward_and_Upward)飞行用了 82 年（1944-2026），所以只要你比这更快，就完全没问题！
