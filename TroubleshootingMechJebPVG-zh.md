**[English](TroubleshootingMechJebPVG)** ｜ **中文** ｜ [中文目录](zh-index)

###### 更多信息见 [Mechjeb wiki](https://github.com/MuMech/MechJeb2/wiki)。

# 主向量制导（Primer Vector Guidance）

主向量制导（Primer Vector Guidance）是一种轨迹优化器的实现，它基于最优控制理论的「间接法」，使用 [庞特里亚金最小值原理](https://en.wikipedia.org/wiki/Pontryagin%27s_maximum_principle) 以及变分法，其综合方式即 Lawden 的 [Primer Vectory Theory](https://ntrs.nasa.gov/search.jsp?R=19760004112)。它用 [Dormand-Prince](https://en.wikipedia.org/wiki/Dormand%E2%80%93Prince_method) Runge Kutta 法作为前向积分器（等效于 Matlab 的 "ode45"）来做多重打靶（multiple shooting），再用 [Levenburg-Marquardt](https://en.wikipedia.org/wiki/Levenberg%E2%80%93Marquardt_algorithm) 作为拟牛顿求根算法（等效于 Matlab 的 "lsqnonlin"），以求得最优解，同时给出边界值问题雅可比矩阵的数值估计。它不做任何线性近似，因此比 PEG 以及其他使用线性重力模型和类似近似假设的制导模型精确得多，代价是计算开销大得多（因此 PVG 运行在自己专用的线程里，并且可能需要若干个 KSP 时间刻才能解出最优控制问题）。现实世界中与 PVG 最接近的算法是 [OPGUID and SWITCH](https://ntrs.nasa.gov/archive/nasa/casi.ntrs.nasa.gov/19690027061.pdf)，它们同样采用变分法，用 Runge-Kutta-Fehlberg 配合拟牛顿法来解求根问题，但对雅可比矩阵做数值积分，或者对滑行段做解析计算。

PVG 的局限在于：它采用的间接法对初值敏感，而且不能用于耗散系统。说得更直白一些，这意味着大气建模极其困难、甚至几乎不可能，对于任何没有针对特定问题加以约束的通用求解器尤其如此。像「不要落到地球表面以下」这类路径约束同样无法实现。这意味着在彻底重写之前，PVG 将始终是一个**仅适用于真空的优化器**。由此得出的最重要结论是：**初始气动飞行阶段的种种复杂性只能由人类用户自己去处理**。

### 目录
**1. 快速上手**

* [设置 MechJeb](#setting-up-mechjeb)
* [控制项](#controls)
* [状态显示](#status-display)
* 基本发射

**2. 俯仰程序调参**
* [弹道抬得过高的发射](#overlofted-launch)
* [俯仰过度的发射](#overpitched-launch)
* [最优发射](#optimal-launch)

**3. 最佳实践**
* [你的 Delta-V 统计必须正确](#your-delta-v-stats-analysis-must-be-correct)
* [PVG 必须能预测未来，而它不会读心](#pvg-must-be-able-to-predict-the-future-and-cannot-read-your-mind)
* [不支持一级半构型](#no-stage-and-a-half-support)
* [起飞后不要调整分级](#do-not-adjust-staging-after-liftoff)
* [不要滥用 G 限制器](#do-not-abuse-the-g-limiter)

**4. 问题诊断**
* [垃圾进，垃圾出](#garbage-in-garbage-out)
* [我的火箭远远越过了远地点：这不是问题](#my-rocket-went-way-over-my-apoapsis-not-a-problem)
* [我的火箭在向下烧：这不是问题](#my-rocket-is-burning-down-not-a-problem)
* [燃烧时间过短的助推器过多，导致过早切换到制导](#excessive-short-burning-boosters-causing-transition-to-guidance-too-early)
* [发动机故障导致已收敛的优化器迭代失败](#converged-optimizer-iteration-failed-due-to-engine-failure)
* [节流限制器掐死了你的油门](#throttle-limiters-killing-your-throttle)
* [航电不足](#insufficient-avionics-problems-my-rocket-starts-burning-straight-down)
* [整流罩自动分级的问题](#issues-with-autostaging-fairings)
* 万向节控制权限不足
* 短燃烧时间带来的困难
* [为什么我关闭 PVG 之后油门就断了？](#why-does-my-throttle-cut-off-after-i-disable-pvg)
* [滑行、目标条件与助推器 ∆v](#coasts-target-conditions-and-booster-v)
* [分级错误：分离发动机放在了错误的级](#incorrect-staging-sep-motors-in-the-wrong-stage)
* [发射到目标平面与 Principia：火箭卡在发射台上](#launch-to-plane-and-principia--rocket-sitting-on-pad)
* [用 Mechjeb 执行 Principia 机动节点](#using-mechjeb-to-execute-principia-maneuver-nodes)

## §1：快速上手

实战示例见 [Early Light Orbital Rocket Tutorial](https://github.com/KSP-RO/RP-1/wiki/Early-Light-Orbital-Rocket-Tutorial-(P&LC)#go-for-launch-or-simulation)。

### 设置 MechJeb

有几件事人人都应当做，它们更像是 MechJeb 配合 RSS/RO 的通用技巧，与 PVG 发射制导没有直接关系；但既然许多「PVG」问题实际上是通用设置问题，下面就列出在 RSS/RO 下使用 MechJeb 时首先该做的几步：

* 目前你应当使用 KSP 1.12.3+。
* 你需要使用 CKAN 中最新的 MechJeb 版本（2.15+）。如果你不用 CKAN，链接在这里：https://ksp.sarbian.com/jenkins/job/MechJeb2-Release/
* 在公用事业菜单（utilities）中：
  * 起飞后节流限制器（throttle limiters）必须全部关闭（或者干脆完全不要用——如果你用了 G 限制器，就必须把它关掉）
  * 「使用 RCS 沉底」（Use RCS to ullage）应当始终勾选
  * 「防止不稳定点火」（Prevent unstable ignitions）可以勾选，但在探空火箭时代应当关掉。
* 在设置菜单中选中「模块被禁用不会切断油门（module disabling does not kill throttle，RSS/RO）」
* 在 KSP 主设置菜单中，你应当把默认油门设为 1.0（严格来说，上面那条 MechJeb 设置最终会恢复默认油门，所以它必须是 1.0）
* 确保你每一级上都有足够的航电
* 确保你的飞行器根部件位于真正的载荷上
* 确保 MJ 的 delta-v 统计是合理的

### 控制项

#### 通用上升制导设置：
* 目标近地点（Target Periapsis），_高度 km_ —— 注意近地点目标越高，实现起来就越来越困难。
* 目标远地点（Target Apoapsis），_高度 km_ —— 小于近地点的值一直到零都会得到圆轨道，负值则给出双曲轨道。
* 燃尽高度（Burnout Altitude），_高度 km_ —— 可以用它指定一个具体的入轨高度。当「提前关机级（Early Shutoff Stage）」（在 PVG 设置子菜单里）没有勾选时，它是唯一可用的选项。（主要用于航天飞机式的发射，例如打到 90x180、在 120km 处对接，或者那些想把所有级都烧干净、并不在意最终远地点是多少的发射。）
* 轨道倾角（Orbit Inc），_度_ —— 目标倾角。注意小于发射场纬度的倾角会迅速变得非常昂贵（大致相当于在低地球轨道上做一次角度差为若干度的变轨机动）。

#### PVG 设置：
这个菜单开头是一张分级列表及各自的 dV 值。你**必须**在本菜单的配置框里使用这张列表中的分级编号，其他任何编号都不会生效。这里还会根据你的其他设置显示诸如「(optimise)」（表示提前关机级）和「(unguided)」（表示无制导级）之类的信息。如果你没有把下面这些设置配置好，PVG 就无法给出正确的上升方案。
* 最小 ∆v（Min ∆v），_m/s_ —— 只有 ∆v 大于该值的级才会被优化器考虑。把这个值提高到足以排除那些只包含沉底发动机之类东西的级。
* 最后一级（Last Stage），_分级编号_ —— 你希望 PVG 使用的最后一级。
* 提前关机级（Early Shutoff Stage），_分级编号_ —— 你希望 PVG 提前关机的级。除非最后一级是固体助推器，否则它应当与你的「最后一级」相同。它的编号不能小于「最后一级」。
* 无制导级（Unguided Stages），_分级编号列表_ —— 那些没有制导的级（如果有的话）。你可以填入逗号分隔的列表 0,1,2，或者一段分级范围 0-2，或者两者的组合。
* 滑行级（Coast Stage），_分级编号_ —— 你希望用来滑行的级，可以在点火之前滑行，也可以在点火之后滑行。如果不需要滑行，就不要勾选它。
* 固定滑行时长（Fixed Coast Length），_秒_ —— 如果你想强行指定滑行时长、而不采用优化器决定的时长，就在这里填入它。
* 自旋级（Spinup stage），_分级编号_ —— 如果你有 RCS，它指定该尝试让哪一级自旋，以及自旋到多少转速（ω，单位 RPM）。
* 自旋提前量（Spinup lead time），_秒_ —— 你认为完成自旋需要多长时间。
* 助推器俯仰起始速度（Booster Pitch Start），_m/s_ —— 火箭垂直上升后达到这一速度时，开始执行初始俯仰程序。默认的 50m/s 通常就够用，但对于 SLT 低的火箭可以调高，对于 SLT 高的火箭可以调低。
* 助推器俯仰速率（Booster Pitch Rate），_deg/s_ —— 最初开始倾倒的速率。必须根据火箭的 SLT（海平面推重比）大致调好。SLT 高需要更高的俯仰速率，反之亦然。（见下文的讨论。）
* Q 触发值（Q Trigger），_kPa_ —— 火箭在多大的 Q（动压）下从俯仰程序（开环制导）切换到闭环制导（PVG）。几乎总是把它留在 10 kPa。
* 某级之后才用 PVG（PVG After Stage），_分级编号_ —— 如果你想让俯仰程序持续得比 Q 触发更久、只在某一级才结束，就用这个选项。几乎总是不勾选它。
* Qα 限制（Qα limit），_Pa-rad_ —— 这相当于攻角限制器，不是可选项。对真实火箭来说 1000-4000 的数值是合理的。一般把它留在 2000。如果火箭会翻跟斗，就减小这个数以获得更紧的约束；如果火箭非常稳定，可以把它调大。在最大 Q 为 30 kPa 时，1000 Pa-rad 大约相当于 2 度攻角。
* 在地图上绘制轨迹（Draw trajectory on map） —— 可视化你的火箭将要走的轨迹以及它将进入的轨道。最好保持勾选，并且每次起飞前都在地图视图里检查你预期的轨道。

### 状态显示

* 火箭分级分析（Rocket Stage Analysis） —— 这些行显示 PVG 是如何分析你的火箭的。第一个数字是逻辑级（第一级、第二级……）。如果它写的是「burn 2」，那指的是 KSP 的第 2 级（对应 MechJeb 里的 ∆v 统计显示，以及 KSP 里的分级控制器）。下一个数字是计划的燃烧时间，单位为秒。再下一个数字是计划的 ∆v，单位为 m/s（真空 ∆v，因为 PVG 只在真空中工作）。括号里的数字是该级剩余的 ∆v，单位为 m/s。对提前关机级它应当是正值，说明燃烧结束后还会剩下一些推进剂；而对其他所有级它都应当是零。如果这些数字不合常理，那说明制导已经糊涂了，你需要重新检查你的设置。
* 轨道（Orbit） —— 这一节根据你当前的设置显示上升之后预期的轨道参数。起飞前再核对一遍这些数字。
* vgo，_m/s_ —— 我们还剩多少 ∆v。
* tgo，_秒_ —— 距离入轨完成还有多久。
* heading，_度_ —— 指令航向。
* pitch，_度_ —— 指令俯仰角。
* 制导状态（Guidance Status） —— 显示制导控制器状态机的状态。
* 收敛次数（Converges） —— 优化器成功求解问题的次数，它应当每秒增加 1。
* 状态（Status） —— 这是 Levenburg-Marquardt 算法的 alglib.net minlmoptimize() 调用返回的状态结果（这是给我看的，大概不是给你看的）。
* N —— 这是最后一次收敛所需的迭代次数，括号里的数字是迄今见过的最大迭代次数。
* 陈旧度（Staleness） —— 最近一次成功的制导解有多旧。它大部分时间应当停在「0s」，如果它开始不断增加，说明制导正在持续失败（同样，考虑使用重置制导 Reset Guidance）。
* Znorm —— 这是最后一次运行时优化器在离求根问题原点多远的地方停下，它应当在 1e-8 或更小的量级。
* 最后失败（Last Failure） —— 如果它以红色显示，表示优化器最近一次失败。优化器**可能**已经恢复，所以这里显示的是**最后一次**失败。检查陈旧度数值和其他指示，判断它当前是否健康。像「Target Conditions Unreachable」这样的错误信息是给人看的，有些则可能表示内部错误和 bug。
* 自动驾驶状态（Autopilot Status） —— 显示整个上升制导状态机的状况（从垂直上升，到开始俯仰，到重力转弯，再到制导的切换）。如果它告诉你姿态偏差很大，那多半是你的火箭控制系统不够用。

## §2：俯仰程序调参

PVG 有着固有的局限，因为它所做的数学完全不知道大气的存在，也不知道地球表面。它会兴高采烈地找出那样的解：气动上不稳定、把你的火箭烤过头，或者把它送到地球表面以下——因为在它看来，这些轨迹也是「最优解」。

这意味着把火箭送出大气层这件事，一开始就得由人类用户自己负责。也就是说，你必须练出这样的本事：根据第一级的 TWR 以及你的目标条件「抬」得有多高，判断 Pitch Start 和 Pitch Rate 该设成多少。分析火箭的最好办法是实际发射一次，然后看 MechJeb 飞行记录器窗口里 Q、AoA 和 Pitch 的曲线图。

要这样设置：打开飞行记录器窗口，确保左上角显示的是「Time」而不是「Downrange」（用「Downrange」距离会把所有有意思的部分压缩在一起，更难解读）。选中 Q、AoA 和 Pitch 曲线图，你应该会看到与下面类似的图。如果你做一次正东方向的发射，却发现 AoA 图是一条平线，那很可能是你的火箭俯仰轴没有对齐正确，这时要么改用 AoS（侧滑角）图，要么用上升制导里的滚转控制调整 90 度，或者在 VAB 里把你的指令舱转 90 度。
