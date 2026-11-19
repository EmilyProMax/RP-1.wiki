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
