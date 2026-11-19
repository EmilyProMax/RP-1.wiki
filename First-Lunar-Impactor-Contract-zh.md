**[English](First-Lunar-Impactor-Contract)** ｜ **中文** ｜ [中文目录](zh-index)

[上一章](https://github.com/KSP-RO/RP-1/wiki/Early-Light-Orbital-Rocket-Tutorial-(P&LC)) -- [主页面](https://github.com/KSP-RO/RP-1/wiki/Early-Career-Tutorial)

_为 RP-1 v4.3.0.0 撰写_

> [!IMPORTANT]
> 本指南会用到两个不包含在 RP-1 Express Install 中的 Mod：Principia 和 Target Intercept Planner（TIP）。这两个 Mod 的用法会在后文说明，但如果你没有安装它们，本指南中的一些步骤会明显不同。
>
> 这并不是在鼓励你使用这些 Mod。尤其是 Principia，它通过引入 N 体引力大幅改变玩法，所以在一个存档进行到一半时换用它并不可取。不过，你可以放心地用 TIP 替换 Lunar Transfer Planner（LTP）。

# 引言

在「Early Satellites」系列项目中任意一个完成「First Scientific Satellite」合同后，「Early Lunar Probes」项目就会解锁。前两个合同是「First Lunar Impactor」和「Lunar Flyby (Uncrewed)」。

<img alt="待补" src="https://github.com/user-attachments/assets/ca543b0c-aa61-4393-95e1-d9c0227613e0" />

<img alt="待补" src="https://github.com/user-attachments/assets/9d7c779b-0b15-4961-a0ed-70b7204f6867" />

你可以在同一次飞行中轻松完成这两个合同，本指南要做的正是如此。为此，我们需要满足以下条件：
* 撞击月球（这是显然的）
* 撞击时仍有电可用
* 在月球高空空间与地面控制保持天线连接

# 准备工作

在开始设计撞击器之前，我们需要先做一些准备。

首先，如果我们还想把科学数据从月球传回地球，就必须拿到「Lunar-Range Communications」。就是这个节点：

<img alt="待补" src="https://github.com/user-attachments/assets/096eaeeb-364b-4c0e-99c7-396e2faefeb7" />

我们必须**手动**购买「Comms Tech Level 1」，我们接下来会用到它。

<img alt="待补" src="https://github.com/user-attachments/assets/d4d4a7a5-8cc9-4bbc-a621-873277318994" />

现实中，第一台月球撞击器（Luna 2）诞生于 1959 年，这可能比你实际游玩时接这个项目的时间要早一些。不过，本指南会使用 1959 年的科技，一是给出一个合理的最低通用标准，二是保持历史准确性。

<img alt="待补" src="https://github.com/user-attachments/assets/72ca2647-27dc-40c9-9ce3-66c42bd9e1cb" />

完成以上这些后，我们前往 KSC。如果你还没有做，请把任务控制中心（Mission Control）和追踪站**都**升级。只有这样才能正常执行轨道机动。追踪站升级还让我们能使用已经购买的「Comms Tech Level 1」升级，并且也能顺便大幅提升通信距离。

<img alt="待补" src="https://github.com/user-attachments/assets/b7bf16ed-7265-4692-abe4-eaaac8bcae0e" />

<img alt="待补" src="https://github.com/user-attachments/assets/04931455-9657-4c5d-82b9-b52695ca9979" />

在这些建筑建造完成前，你可以先模拟你的飞行器，但需要在发射台上时间加速到它们完工。本指南会假定它们已经建造完成。

以上都完成后，我们就可以开始设计月球撞击器了。
