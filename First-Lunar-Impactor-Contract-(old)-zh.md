**[English](First-Lunar-Impactor-Contract-(old))** ｜ **中文** ｜ [中文目录](zh-index)

> [!CAUTION]
> 本指南已重写。请前往 [https://github.com/KSP-RO/RP-1/wiki/First-Lunar-Impactor-Contract](https://github.com/KSP-RO/RP-1/wiki/First-Lunar-Impactor-Contract) 获取更准确的指南。此旧版本将保留作存档之用。

*适用于 RP-1 v4.3.0.0*

> [!IMPORTANT]
> 本指南将使用 Target Intercept Planner（TIP）和 Principia 这两个 Mod。如果你没有使用这些 Mod，本指南依然会有帮助，但部分步骤可能与你实际会做的不一样。主要是：在 Principia 中获取月球交会的过程与原生拼接圆锥（patched conics）差异显著，并且 TIP 的界面与 Lunar Transfer Planner（LTP）略有不同，但两者足够相似，基本用法是一样的。

# 简介

在接下「Early Lunar Probes」项目（完成 Light/Heavy Satellites 合同后解锁）后，最先呈现给你的两个合同是「Lunar Flyby (Uncrewed)」和「First Lunar Impactor」。不过，在同一次飞行中完成这两个合同相当容易，本指南正是要这样干。

<img alt="Lunar Flyby (Uncrewed) 的合同菜单" src="https://github.com/user-attachments/assets/f83de6a6-e5bc-41ce-bbe0-7e04acbc3f73" />
<img alt="First Lunar Impactor 的合同菜单" src="https://github.com/user-attachments/assets/ccde40e1-b445-4986-ae76-e82adc2c9f41" />

要想在一次飞行中完成这两项，我们只需让一架装有天线、能把科学数据传回地球的飞行器撞上月球。其余所有要求都会因此自然满足（月球撞击器必然会超过 40 kg、速度会快于 2450 m/s 等等）。

# 科技

我认为所需的*最低限度*研究如下：
<img alt="本指南所用的科技树" src="https://github.com/user-attachments/assets/2dd93336-e0f4-4c55-bc45-be7b660a380f" />

当然你可以使用比这更高级的科技，但本指南将使用这些，并且应当与任何尝试这些合同的人的科技水平相符。

这里最重要的科技是「Lunar Range Communications」。你需要「Comms Tech Level 1」，这是必须*手动购买*才能使用的。

<img alt="通信科技升级的悬停菜单" src="https://github.com/user-attachments/assets/3115add8-c176-4919-aca5-614e6dd4ee9c" />

此外，你必须分别把追踪站和任务控制中心（Mission Control）各升级一次。这会显著延长你的通信距离（+14 UHF dBi），更重要的是解锁拼接圆锥和机动节点，让任务规划真正成为可能。

<img alt="追踪站升级菜单" src="https://github.com/user-attachments/assets/043ab1c0-f136-4199-9f1b-1d87c62422fa" />

# 撞击器

我们先设计撞击器本身，然后再在它基础上扩展。

首先，我们从一个程序化航电核心开始。我们把它设为 Near-Earth。本指南会用铝箔外观来标记航电核心。暂时不用管它的性能参数，我们稍后再设置。

<img alt="Near-Earth 航电核心" src="https://github.com/user-attachments/assets/4dba1a91-ea88-4eed-804a-82d7689392a2" />

我们要给它加一些实验，这可以通过点击「Configure Experiments」按钮完成。我们要选那些运行时间不超过几个小时的实验，因为运行时间更长的实验在我们撞上月球之前几乎产生不了科学点。这样留给我们的就是这些实验：

<img alt="我们撞击器上的实验列表" src="https://github.com/user-attachments/assets/15410360-859d-4a1a-b9eb-3765c3e35f68" />

# 通信（或：给傻瓜看的 RealAntennas）

右键点击航电核心，打开「Communications」标签页。我们要给它加一根外部天线，而撞击器上装多根天线没有任何好处，所以先把航电核心自带的天线移除。

<img width="281" height="74" alt="撞击器自带的天线已被禁用" src="https://github.com/user-attachments/assets/b55a6417-70d1-4c6d-b01b-e4e6c911103e" />

现在，给飞行器加一根 Communotron 16。

<img alt="天线" src="https://github.com/user-attachments/assets/1ffce745-e609-4736-ab58-846ba29bba3f" />

到目前为止，我们不用考虑天线和通信也过得去，但一旦你开始执行月球距离级别的任务，天线就会成为极其重要的设计考量。

让我们从天线的两个最重要的设置开始：「Transmit Power (dBm)」和「RF Band」。

先说后者，RF 频段决定天线以什么无线电频率接收/发射。目前我们解锁了两个频段：VHF 和 UHF。它们各有以下优缺点：

* VHF：频率较低。最大带宽较低（科技等级 1 时为 13 bps），但衰减较小（信号随距离衰减得更慢）。地面站在发射/接收 VHF 这类低频段时表现较差。
* UHF：频率较高。最大带宽较高（科技等级 1 时为 32 bps），但衰减较大（信号随距离衰减得更快）。地面站在发射/接收 UHF 这类高频段时表现更好。

值得注意的是，DSN 站（在月球距离上你要连接的就是这些）对 UHF 的接收能力比 VHF 强得多，足以抵消更高的衰减，这意味着一般来说，在「打电话回家」时 UHF 的距离表现更好。这就是为什么我们要把这根天线做成 UHF 天线。

现在说发射功率。提高它会增加天线的距离以及给定距离下可达到的带宽，代价是主动发射时需要更多电力。小心这个滑块，因为这些效应是*指数级*的：dBm 提高 10 会让距离增加 3.16 倍（平方反比），但功耗增加 10 倍。在最大值 60 dBm 时，发射可能消耗数千瓦电力，即使大电池也会很快耗尽。我们希望在仍能获得可接受带宽的前提下把它设得尽可能低。

那么，我们怎么知道该往天线里灌多少功率？点击「Antenna Planning」。

<img alt="天线规划器窗口" src="https://github.com/user-attachments/assets/f1eeea38-b100-4d50-8354-51d21dc76f88" />

在这里，我们可以填入几个因素（站点科技等级、我们的天线、地面站、距离），它会返回在这些条件下我们能得到的带宽。

这里，我们希望地面站等级为 1，主天线为我们刚放上去的 Communotron，对端为某个 DSNTrackingStations（应当是「Best Station」），然后点击远程天体预设中的「moon」按钮。现在它应该显示「no connection」，因为天线没有得到足够的电力。

> [!NOTE]
> 如果你使用 Principia，可能需要调整这里生成的距离。最大距离应约为 406.7 Mm，最小距离为 356.4 Mm。

<img alt="配置正确的天线规划器，30 dBm。" src="https://github.com/user-attachments/assets/a2bafb73-4662-40e2-b005-ccda83958fd2" />

现在，我们可以调整功率滑块，直到获得良好的带宽。先把它设得足够高，让它真正建立连接，也就是 4 个数字都不为 0。对我来说是 33 dBm。

<img alt="33 dBm 时的天线规划器。" src="https://github.com/user-attachments/assets/7d7acaf1-d82a-4813-b91e-f279161a266e" />

不过，什么才算良好的带宽？

我们飞行器上的每个实验都要传输，而每个实验传输所需的带宽正好等于该实验的数据速率（Data Rate）。对我们来说，这些数据速率是：

实验|数据速率
-|-
Telemetry Analysis|1.5 b/s
Barometer|1.0 b/s
Thermometer|1.0 b/s
Mass Spectrometer|1.1 b/s
Early TV Camera|1.1 B/s (8.8 b/s)
**总计**|**13.4 b/s**

这意味着，为了同时传输飞行器上的所有实验，我们至少需要 13.4 bps 的带宽。这比我们目前得到的 1 bps 高得多！

让我们提高天线功率，直到 Tx 速率至少达到 13.4 bps。我们只需要 Rx 速率不为 0，所以可以忽略它。

对我来说，达到正确带宽需要 45 dBm！带宽以 2 的幂次步进，所以这是 16 bps 的带宽。

<img alt="45 dBm 时的天线规划器" src="https://github.com/user-attachments/assets/f86bd805-4a42-4aad-97bb-871155df6021" />

列出的主动功耗高达 411.52 W！我们最多只会用掉其中约 84% 的带宽（使用低于最大值的带宽可节省电力），所以不会那么高；我们将「只」用 342 W 的电力……

> [!TIP]
> 调整「Active Transmission Time」滑块会影响载具组装楼（VAB）中电力模拟所使用的功耗。你可以设置它来模拟天线用多少电力。Kerbalism 的窗口用它来给出你飞行器的预估电池寿命。

如果我们去掉 Early TV Camera，最大带宽会降到 4.6 bps。损失科学点很难受，但这会把天线的功耗削减到大约三分之一，而且我们很快就会从月球轨道器获得大量科学点，所以这是个划算的取舍。

这刚好略高于 4 bps 的带宽档位，所以我们可以选择受带宽瓶颈限制、以科学点产生速度的 87% 进行传输，或者多加一点功率达到 8 bps、获得完整带宽。升到 8 bps 需要 42 dBm，在 4.6 bps 的传输速率下峰值天线功耗为 120 W。到 4 bps 需要 39 dBm，在最大传输速度下峰值天线功耗为 104 W。我觉得为了更多科学点多花 16 W 是值得的，所以我的天线用 42 dBm。

<img alt="42 dBm 时的天线规划器" src="https://github.com/user-attachments/assets/5d7bea70-e171-4fc9-810d-cd3de7fc7f27" />

现在，等我们抵达月球，就能放心地传输科学数据了！

# 建造撞击器

要撞上月球，我们首先得真的能到达那里。

先假设我们能把当前这架飞行器送入低地球轨道。先设计撞击器，然后再建造能把撞击器送入轨道的运载火箭，是个好主意。

查看 Δv 地图，我们会发现从低地球轨道进入月球转移轨道大约需要 3150 m/s 的 Δv。执行这一机动的点火称为跨月注入（Trans-Lunar Injection，TLI）。

在这个科技等级，最好的发动机是 XLR35-RM-1，它是 XLR11（带 4 根管子的那个）的一个配置，在 Early Rocketry 节点解锁。如果你已解锁，RD-0105 更好，但本指南将使用 XLR11。AJ10-37 在这个科技等级也已解锁，但可靠性差，使用风险自负。

我们装一个等网格模块化储罐，把 XLR35 装上去。稍后我们会调整储罐大小以达到所需的 Δv。

<img alt="撞击器，现在装了燃料储罐和发动机" src="https://github.com/user-attachments/assets/318a7b3f-92d5-433a-821c-e95697a1843d" />

我们还需要一些 RCS。再装一个等网格储罐（我用程序化储罐，因为它更小，但影响不大），把它做得极小（10 mm 即可）。然后装上 RCS 推力器；我会用 28/45 非斜角非弯头版本，在发动机旁边装上三个。把 RCS 配置设为 HTP，然后把空储罐装满它。

<img alt="撞击器，现在又装了一个燃料储罐和 RCS" src="https://github.com/user-attachments/assets/c89b80dd-572a-4909-9aa6-225369303b8b" />

现在，把主燃料储罐加大。记住，执行 TLI 需要 3150 Δv，但瞄准 3200 Δv 更稳妥。XLR35 还使用低温燃料！我们会在低地球轨道停留几分钟到一小时半不等，所以可能会有燃料蒸发损失！蒸发损失是个很深的坑，但在这个情况下我们可以多加约 100 Δv 来补偿。这样我们的目标就是大约 3300 Δv。

我最终选定了这个：

<img alt="主燃料储罐尺寸已固定的撞击器" src="https://github.com/user-attachments/assets/67e229f6-f179-4daa-81a5-379b23ee1ae7" />

最后，我们需要更新航电核心。现在它没有可控质量，而且电池太大。我们来修好这一点。

这个撞击器差一点到 3 吨，所以我们把航电重量上限也设为 3t。另外，我们可以把电池容量降到 20 MJ。我们稍后再微调电池容量，但这是个不错的起点。

<img alt="探测器核心参数已更新的撞击器" src="https://github.com/user-attachments/assets/f1a6f508-e9bb-408a-913a-51554aed45b9" />

现在，我们有了新问题：航电核心本身就要消耗高达 119 W 的电力！而且与天线不同，它会持续消耗这么多电力！

我们可以在飞行中点击「permanently disable avionics」按钮来解决这个问题。问题是，这是我们唯一的航电核心，而如果所有航电核心都被这样永久禁用，那么我们的实验和传输也会关闭！

为了修复这个修复，我们可以加第二个航电核心，这次用一个微型科学核心。它不需要电池，而且我们可以拆掉它自带的天线。把它做得尽可能小。

<img alt="科学核心" src="https://github.com/user-attachments/assets/e4869577-73d6-424f-85f0-65547948f1bf" />

这个科学核心实际上除了确保在我们禁用 Near-Earth 航电时整架飞行器不会关机之外，什么也不做。就这样，我们甩掉了 119 W 的功耗。

所有这些改动总体上让撞击器轻了一些，所以现在我们的 Δv 高了很多。让我们再把燃料储罐变小。这导致撞击器的质量偏低，于是我们可以进一步降低重量上限，这又减少了储罐需要的大小……经过一番微调，我们得到这个设计：

<img alt="最终撞击器设计" src="https://github.com/user-attachments/assets/185198da-cc61-447f-826c-8ec36e6673af" />

> [!NOTE]
> 对于月球撞击器来说这相当重；有了更后期的科技，你可以做出比这轻得多的撞击器。这是一个「穴居人化」（cavemanning）的例子：用比你本该使用的更低的科技等级执行任务。这里的穴居人化是为了造出一个「最低共同标准」示例，但现实中你大概应该拥有稍微更好的发动机科技再干这个。

# 测试撞击器

我们可以跳过把撞击器真正发射入轨这个繁琐步骤，直接从撞击器已在轨道上开始。不过，我们不能只是把撞击器放进一个圆轨道就完事了。

这里，我们可以使用 Mod Transfer Intercept Planner（或 Lunar Transfer Planner）。它会告诉我们 TLI 的最优轨道参数。

> [!NOTE]
> TIP 可以在 VAB 中使用，但它相当容易出 bug。我建议离开 VAB 获取 TIP 读数。

点击「Required Δv」字段下方的 + 按钮，并确保 + 按钮左侧的按钮显示为「Next Window」。把飞行时间设为任何听起来合理的值（本指南将使用 3.5 天）。

<img alt="TIP 窗口读数" src="https://github.com/user-attachments/assets/fd969d1c-ade8-478b-bd9f-ecc7acdd62fe" />

这告诉我们，在 15 小时 27 分钟后，我们将有一个发射窗口，倾角为 28.53°（我们从卡纳维拉尔角发射），LAN 为 358.28°。如果我们进入这个轨道，就能在轨道上某处执行一次 3138.77 m/s 的 Δv 点火，点火后大约 3.5 天我们将到达月球附近。

我们可以通过把相应数值填入模拟窗口「Start in Orbit」模式中的轨道参数来模拟这一点。

<img alt="模拟器窗口，已填入合适的轨道参数" src="https://github.com/user-attachments/assets/eaebf0f4-0e9e-4f0f-8da6-caf5d12650a4" />

来模拟吧！如果一切按预期工作，撞击器现在应该在地球轨道上，运行在与月球大致相似的平面内。

为了真正执行点火，请按以下步骤操作：

> [!NOTE]
> 本流程使用 Principia，如果你使用原生拼接圆锥，情况会完全不同！

1. 确保发动机和 RCS 已分级、RCS 已开启、天线已展开。
2. 点击工具栏中的图标打开 Principia 窗口。
3. 点击「Flight plan...」。
4. 点击「Create flight plan」。
5. 点击「Add maneuver」。

<img alt="Principia 飞行计划器" src="https://github.com/user-attachments/assets/727708f3-8c09-4546-a863-6b5294a0fb62" />

6. 打开「Show on navball」。
7. 确保「Maneuvering frame selection」设为 Earth-Centered Inertial。
8. 把「Δv tangent」设为 TIP 的 Δv 读数。
9. 把「Plan length」设为足够覆盖整个任务（4 天应该足够）。
10. 把「Plotting frame selection」（Principia 主窗口，不要改「Maneuvering frame selection」）切换到 Moon-Earth Orbit (MEO)。飞行计划窗口应该会显示「Maneuver frame differs from plotting frame」。

> [!NOTE]
> 如果你使用 RSS，它叫 MEO。如果你使用 Sol，它则叫 LEO（Luna-Earth Orbit）。本指南将使用 MEO，但所有截图会使用 LEO。

11. 双击月球以聚焦它。
12. 增大「t initial」的值，直到轨迹经过月球附近或进入月球。

> [!IMPORTANT]
> 探测器必须撞击月球朝向地球的那一面，才能传输科学数据！

<img alt="Principia 飞行计划显示月球撞击" src="https://github.com/user-attachments/assets/c7a7aef8-ffda-45ee-a86b-8881a6517304" />

恭喜！你现在已经走上月球撞击的正轨。剩下的就是执行点火。

MechJeb 有一个叫「Maneuver Planner」的实用工具，可以让飞行器自动执行机动点火。

<img alt="MechJeb Maneuver Planner 窗口" src="https://github.com/user-attachments/assets/a5708ab4-6a97-4027-80b9-6e829d9821e2" />

要执行点火，只需按「Execute next node」按钮，MechJeb 会替你完成其余工作。确保「RCS Burn」处于关闭状态。

在 MechJeb 把时间加速到机动点、让你对准节点并完成点火之后，你应该正处在撞击月球的航线上，但你的轨迹可能并不完全是你计划的那样。也许它甚至没有撞向月球！

<img alt="预期轨迹与实际轨迹不同" src="https://github.com/user-attachments/assets/2f804e33-d902-4a57-9f33-8a6f110fa554" />

这需要 RCS 修正！请执行以下操作：

1. 删除你刚点火执行的机动。
2. 点击「Rebase」。这会把飞行计划重置为飞行器的当前状态。
3. 点击「Add maneuver」。
4. 把「t initial」设为大约一小时之后。
5. 点击「Active RCS」。
6. 把「Maneuvering frame selection」设为 ECI。
7. 调整 Δv 滑块，直到得到你想要的撞击点。这应该只需几 Δv 就能完成。

<img alt="修正后的轨迹" src="https://github.com/user-attachments/assets/74dbbd12-f086-4ca5-a5b1-10606cf00059" />

8. 在 MechJeb Maneuver Planner 窗口中把「RCS Burn」切换为*开*，并点击「Execute next node」。

之后，你的轨迹应该就是你想要的了。

<img alt="前往月球的最终轨迹" src="https://github.com/user-attachments/assets/f050dbf4-5a6a-4e95-9657-fa49fa3843ee" />

一旦你确定了轨迹和撞击点，右键点击你的 Near-Earth 航电核心（不是科学核心），点击「Disable avionics permanently」。一旦你这样做，你就再也无法控制这架飞行器了！提醒一下，我们这样做是为了削减功耗；航电核心是我们最大的耗电项之一，如果不这样做，抵达月球时我们的电量就不够了！

这时，我们只需坐等撞击器翻滚着飞向月球。我们会从近地太空（Low Space Earth）到远地太空（High Space Earth），再到远月太空（High Space Moon），最后到近月太空（Low Space Moon）；这每一个都是不同的实验情境，都会产生科学点。如果我们的天线工作正常，这些数据会直接传回地球，而不会被存进撞击器的硬盘（如果它有一个的话）。

<img alt="撞击后的月球表面" src="https://github.com/user-attachments/assets/74fe3fdf-dba3-40d9-b877-fa6aaeb5508a" />

这时，两个合同都应被标记为已完成！

> [!IMPORTANT]
> 有一个已知的 Sol bug 会导致 First Lunar Impactor 合同无法完成。如果你确信自己本该完成该合同，但它没有被标记为已完成，那么按 Alt+F12，进入 Contracts > Active，作弊完成该合同。别难过，这是你应得的。

你可能会注意到撞击器的电池里还剩下很多能量。在我的情况下，撞上月球时我还有大约 18.5 MJ 的能量，而这次飞行中 Near-Earth 航电还保持了超过两小时的开启状态；取决于你在轨道上停留多久，你可能用得更少。我们把能量需求高估了一个数量级！

让我们回到 VAB，把电池降到只有 2 MJ。这给了我们 Δv 的大幅提升，而当我们把储罐相应缩小后，总质量不到 2t！我们可以把 Near-Earth 航电的可控质量从 2.5t 降到 2t，成本也随之可观地下降。

<img alt="撞击器现在不到 2t" src="https://github.com/user-attachments/assets/2236fe58-81dc-4a30-bd5a-c5e94f16281c" />
