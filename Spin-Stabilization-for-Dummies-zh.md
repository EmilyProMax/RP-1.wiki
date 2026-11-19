**[English](Spin-Stabilization-for-Dummies)** ｜ **中文** ｜ [中文目录](zh-index)

在任何 RP-1 航天计划的头几年里，航电都又大又重。许多早期轨道火箭的做法是：只在一级上装制导设备，那里质量对 Δv 的影响要小得多。这包航电会一直保留到远地点，用氮气 RCS 把一组自旋稳定的上面级（kick stage）对准入轨方向。任务完成后，航电在入轨前被抛掉，从而省下大量 Δv。

![入轨 50 吨：1× XASR-bee、2× JPL-bee，RD103 与 101 在发射台上点火。储罐 3。](https://i.imgur.com/cKQeP02.png)

注意这些 1.25m 的「bee」级，非常短粗。相比 0.38m 版本，这大幅提升了自旋稳定性；而 0.38m 版本还能省工装成本、也完全在发射台限制之内。即便如此，这枚火箭到末级燃尽时也已经「摇晃」——也就是绕着航向画圈——大约偏了 15°。这叫[进动](https://en.wikipedia.org/wiki/Precession)。同样的时间里，0.38m 版本进动会严重得多，可能有 60°，浪费更多推力，多半就入不了轨了。

这种不稳定的原因是：旋转的物体「想要」绕它最稳定的轴旋转，只要放任足够久，它就会漂向那根轴。最稳定的轴，就是最难被转起来的轴，也就是转动惯量最大的轴：

![数学真有趣！](https://slideplayer.com/slide/4773726/15/images/56/Rotational+Inertia+%28Moment+of+Inertia%29.jpg)

火箭越长越细，自旋稳定时就越不稳定。有些情况下，你会想造一个从长期自旋稳定出发设计的探测器，比如把月球轨道器射出近地轨道后就自旋起来，好在 3 天飞行里不用给航电供电。这类探测器要造得[尽可能胖](https://vignette.wikia.nocookie.net/2001/images/c/cc/Space_station_v.jpg/revision/latest?cb=20091214012911)，才能在长时间尺度上保持稳定。

旋转物体为什么会有这种「想要」改变自旋轴的怪癖，背后的细节既漂亮又充满数学！如果你感兴趣，可以看看关于[中间轴定理](https://en.wikipedia.org/wiki/Tennis_racket_theorem)（也叫[贾尼别科夫效应](https://www.youtube.com/watch?v=REUg34jnOnQ)）的[视频](https://discordapp.com/channels/319857228905447436/319857228905447436)、[文章](https://en.m.wikipedia.org/wiki/Tennis_racket_theorem)和[论文](https://issfd.org/ISSFD_2017/paper/ISTS-2017-d-047__ISSFD-2017-047.pdf)。
