**[English](RP-1-v2.x-Early-Career-Tutorial)** ｜ **中文** ｜ [中文目录](zh-index)

恭喜你成功发射了第一枚火箭！现在该开始建造越来越大、越来越大的火箭了。

* [后续合同](#next-contracts)

**1. 建造 V-2**
* [V-2 基本设计](#v-2-basic-design)
* [发动机与整流罩](#engine-and-fairing)
* [近地航电](#near-earth-avionics)
* [带发动机整流罩的尾翼](#fins-with-an-engine-fairing)
* [干质心与 RCS Build Aid](#dry-center-of-mass-and-rcs-build-aid)
* [用 MechJeb 驾驶下靶场火箭](#flying-a-downrange-rocket-with-mechjeb)
* [诊断飞行](#diagnosing-the-flight)

**2. 后续步骤**
* [首次发射的行动后复盘](#first-launch-after-action-review)
* [但万一出了岔子呢？](#but-what-if-something-went-wrong)
* [购买科技节点](#buying-tech-nodes)
* [接受更多合同](#accepting-more-contracts)

### 后续合同

如果你没能越过卡门线，那也应该非常接近了。再发射一次你的火箭；你很可能只是运气不好，碰上了残差与偏差（residuals and variance）。随着本教程继续推进，你可能会发现自己与我所在的进度越来越不同步，但请尽可能跟上其中的概念。每一局游戏都不一样！让我们前往任务控制中心，看看接下来该做什么。

* **Downrange Milestone (3000km)** 你的太空计划的重大里程碑。需要一枚 ΔV 达到 6000m/s 的火箭。追求速度的玩家会尽快完成它。
* **Altitude Sounding Rockets** 一个简单、可重复的合同，最好用 Aerobee 完成。它们有 2 种难度。每次完成之间有 90 天冷却时间。这些合同是可选的，虽然它们不会让你更接近完成一个项目，但确实能带来信心。
* **Downrange Distance LV Development** 一个可重复的合同，通常由 V-2 或类似的火箭完成。同样有 2 种难度和 120 天冷却时间。这些合同是可选的，虽然它们不会让你更接近完成一个项目，但确实能带来信心。
* **Suborbital Return** 可以用经过科技升级的 Aerobee 或 V-2 完成。加上降落伞并安全回收至地球。这也会提供一些早期科学点。此合同是必需的。
* **Low Space Biological Sample** 可以用经过科技升级的 Aerobee 或 V-2 完成，但需要用 Early Tracking Systems 解锁生物样本舱。在首个任务之后。这些合同中的第一个是必需的，之后还有一些可选的合同，能带来信心（要求逐次提高）。
* **Low Space Film Return** 需要 V-2 级别的火箭。这些合同中的第一个是必需的，之后还有一些可选的合同，能带来信心（要求逐次提高）。

注意，接受这些早期合同中的任何一个，通常就无法再接受其他合同。X-Plane 合同（如果当初选择的是 X-Planes 项目而不是两个火箭项目）不会冲突。一旦你接受了一个探空火箭合同，其他合同就会消失，但当你完成或中止所接受的合同后，它们会重新出现。

与 V-2 和其他大型火箭相比，Aerobee 便宜且建造快速。一般来说，只要 Aerobee 能完成任务，就绝不要造 V-2，这是个好习惯。这一点尤其重要，因为它们在不同的发射场（LC）建造，因此可以并行建造。

在接受任何新合同之前，我建议先退出并保存游戏。可以把这个存档叫作「before accepting contract」之类。这样做是为了防止你造不出能完成刚接受的合同的火箭。

这些合同中有许多的参数多少是随机化的，所以你看到的内容不会和我的完全一致。它们会随时间更新，不过你可以拒绝一个合同，让它立即重置，也许能得到更好的参数。

![](https://i.imgur.com/yDCBJw0.png)

我的合同 Downrange Distance LV Development（中级）要求火箭能把 315 单位的 SoundingPayload 运送 170km 的下靶场距离。此外，合同要求火箭在前 50s 内完全可控（制导），并且必须达到 140km 的高度。既然知道了需求，那就来造一枚 V-2 吧！

## §1：建造 V-2
