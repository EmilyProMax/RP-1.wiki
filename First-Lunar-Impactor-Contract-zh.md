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

# 设计撞击器

我们先设计撞击器部分，稍后再加上把它送入近地轨道（LEO）的火箭。

首先，放置一个航电核心。我们把它做成近地（Near-Earth）核心。电池容量和可控质量稍后再调。

<img alt="待补" src="https://github.com/user-attachments/assets/e6727b26-1dfd-43d5-901b-1f3a2ee67d6a" />

现在在它上面再加第二个航电核心。把它做成科学（Science）核心。可以把它的电池去掉。我们还要把它做得尽可能小。稍后你就会明白为什么。

<img alt="待补" src="https://github.com/user-attachments/assets/27b4447a-25d6-489f-aa4d-512c10aba695" />

在最上面，加一根「Communotron 16」天线。这将是我们主要使用的天线。

<img alt="待补" src="https://github.com/user-attachments/assets/df9c521a-9b5f-4c64-9870-58e40c886a7d" />

## 配置天线

RP-1 使用 RealAntennas 这个 Mod，它让天线与通信变得复杂得多。本节将作为一个实际例子，演示在必须折腾天线设置的情况下该如何使用天线。

首先，我们来解释天线 PAW 里的每一项设置。

* `Transmit Power (dBm)`：这是你要调整的主要设置。它控制天线在满带宽发射时消耗多少功率。提高它会增大天线的通信距离，但也会增加天线的有功功耗。**我们希望把它设得尽可能低，同时保持可接受的带宽。**
* `Tech Level`：这项应为 1，且文字应是白色而不是橙色。如果值为 1 时文字是橙色，说明你没有在研发中心购买该升级。
* `RF Band`：这控制天线使用的射频频段。在低频（VHF）下带宽更差，DSN 站的距离也会缩短，但较小的地面站以及飞行器之间的通信距离会更好。在较高频率（UHF）下带宽更好、DSN 距离更远，但与较小地面站以及飞行器之间的连接会更差。我们要用这根天线从月球传回科学数据，所以应使用 UHF。
* `Active Transmission Time`：这模拟你实际使用了天线最大带宽的百分之多少。例如设为 50% 时，Kerbalism 窗口里对电量续航时间的估算只会按天线有功功率的一半来计算。这一项在 VAB 之外没有任何影响。

现在打开天线规划（Antenna Planning）窗口。我们要靠它来确定天线带宽，它也是优化天线的关键工具。它看起来应该是这样：

<img alt="待补" src="https://github.com/user-attachments/assets/d79b07cf-ac15-4f81-80ea-7e2f17ce0c7d" />

我们需要确认以下设置已经设好：
* `Ground Station (Planning) TechLevel` 应设为 1。如果不是，调整滑块到 1，然后点击 `Apply`。
* `Ground Station Sort Order` 应为 `RxGain` 和 `Desc.`。
* 点击左侧列表中的 Communotron 16 条目。
* 点击右侧任意一个 `UHF 50 dBm` 站点（选哪个都行）。
* 在 `Remote Body Presets` 分区里点击 `Moon`，以设定月球的远地点和近地点。
  * Principia 可能会把这个预设弄乱一点，所以你最好手动把 `Distance Max` 设为 405.5 Mm、`Distance Min` 设为 363.3 Mm，这两个数值与月球实际的远地点和近地点相符。

做完这些后，窗口应该长这样：

<img alt="待补" src="https://github.com/user-attachments/assets/41ca6c3b-c694-4abb-99e8-3db925901ded" />

注意窗口底部显示的内容：我们的发射速率（Tx）是 0 bps，因此没有建立连接！

> [!NOTE]
> 要建立连接，Tx 和 Rx 都必须非零。不过只要 Rx 速率不为 0，它的具体数值并不重要，所以我们只需关注 Tx 速率。

如果提高 dBm 滑块，我们最终会看到 Tx 速率升到 1 bps，「无连接」的提示也随之消失。在我这里，这发生在 33 dBm。

现在我们知道怎么查天线的带宽了，但带宽到底应该取多少呢？

## 实验

我们携带的每个可传输的科学实验都有一个「数据速率（Data rate）」。它既是实验产生数据的速率，也是传输该实验所需的带宽。

至于要带哪些实验，考虑以下几点：月球撞击器通常会在月球周围的高空空间停留几小时，但在撞击前只会在低空空间（250 km 以内）待几分钟。因此，我们只应携带能在这些时间段内合理完成的实验。

在当前科技水平下，我们已解锁以下实验：
* Telemetry Analysis：随航电核心自带，不需要额外选择。它只需 5 分钟，所以应该运行它。
* Barometer：只需 10 分钟，应该带上。
* Thermometer：同样只需 10 分钟，应该带上。
* Radiation Detector 1：需要 91 天，对这次任务来说太长了，跳过。
* Magnetometer 1：需要 30 天，还是太长，跳过。
* Mass Spectrometer 1：需要 2 小时。这个时长足以在月球高空空间拿到不错的科学数据，但对低空空间来说太短。眼下先带上它。
* Micrometeorite Detector：需要 91 天，跳过。
* Early TV Camera：需要 40 分钟，时长还算可以，我们暂时带上。

这样剩下的实验就是：

<img alt="待补" src="https://github.com/user-attachments/assets/cdeb8415-a7e9-4953-a6e2-2b92db88ed2d" />

……以及它们的数据速率：

实验|数据速率
-|-
Telemetry Analysis|1.5 bps
Barometer|1.0 bps
Thermometer|1.0 bps
Mass Spectrometer 1|1.1 bps
Early TV Camera|1.1 Bps (8.8 bps)
**总计**|**13.4 bps**

这意味着我们至少需要 13.4 bps 的天线带宽，才能让数据传输速度快于产生速度。

在 RealAntennas 中，天线带宽按 2 的幂次递减（即逐次速率减半），而 TL1 UHF 的带宽从 32 bps 起，也就是说大于 13.4 bps 的最低带宽是 16 bps；两者之间没有别的带宽档位。

> [!NOTE]
> UHF 的实际最大带宽是 31.5 bps，不是 32 bps。天线调试窗口会显示多出来的小数位，而天线规划器不显示。本指南会按 1-2-4-8-16-32 bps 来说，但要知道实际带宽都比这些值略小一点点。

于是，我们把天线带宽设为 16 bps。

<img alt="待补" src="https://github.com/user-attachments/assets/2722a293-65d2-4004-9aad-7f67c75ca3a2" />

这样可行，但看看天线上的 `Power (Active)`。它一路涨到了 411.52 瓦！仅仅一根天线就要这么多功率。值得庆幸的是，只有当天线用满 16 bps 带宽时才会耗这么多功率，而我们峰值时也只用到 13.4 bps，而且很多实验只运行几分钟，所以实际功耗会比这个值低一些。

最大的元凶是 Early TV Camera，它占用了我们一半以上的带宽。算一下就能发现，完整传输一次 Early TV Camera 要消耗 550 kJ 能量（411.52 W * 40 min * [8.8 bit/s / 15.8 bit/s]），对我们要做的事来说实在太多了。

如果去掉 Early TV Camera，我们得到的数据速率如下：

实验|数据速率
-|-
Telemetry Analysis|1.5 bps
Barometer|1.0 bps
Thermometer|1.0 bps
Mass Spectrometer 1|1.1 bps
**总计**|**4.6 bps**

别忘了启动每一个实验！

这个带宽挺尴尬，因为速率减半意味着我们的天线只有两个选择：4 bps（略微太慢）或 8 bps（明显太快）。比较一下两者：

-|4 bps|8 bps
-|-|-
Power (dBm)|39 dBm|42 dBm
Power (active, W)|103.59 W|206.40 W
Active Transmission Time|117.95% (100%)|58.228%
Peak Power Draw after ATT (W)|103.59 W|120.18 W

如果选 4 bps，我们在月球低空空间传回的数据会少大约 15%，但天线会少用大约 14% 的功率。这个取舍是否值得由你判断，不过我会选择 8 bps 的天线。

<img alt="待补" src="https://github.com/user-attachments/assets/84cda8ba-3be9-4eb5-a202-2395cddcd4f2" />

最后，我们应该禁用航电核心里的天线。每个航电核心都自带一根天线，比我们用的 Communotron 16 稍差；如果不禁用，它们会白占质量和成本。关闭方法是：逐个进入航电核心，在 `Communications` 分区下点击标有 `Antenna` 的按钮，让它旁边的文字显示为 `Disabled`。

<img alt="待补" src="https://github.com/user-attachments/assets/5fc90f56-19e7-4995-8636-b233e3de6039" />

## 发动机

现在加两个燃料贮箱。第一个我放程序化贮箱，因为与模块化贮箱相比，小的程序化贮箱在相同湿重/干重下能做得更小；我还要把这个贮箱做成等网格（isogrid）结构，因为在当前版本的 RP-1 中，等网格贮箱相对常规贮箱和气球贮箱有点过于强势。这个贮箱还要设成高压。它将存放 RCS 燃料。

第二个贮箱我用模块化贮箱，因为我觉得它更好看，同样把它做成等网格。发动机燃料就存在这个贮箱里。

把两个贮箱的直径都设为与探测器核心一致，但先不要动贮箱的长度。

接下来加发动机。在当前科技水平下，最合适的发动机是 RD-0105，它的真空比冲优于同级其他所有发动机。如果你只用美国发动机，那么 Agena 发动机（我推荐 XLR81-BA-1 配置）也可以，只是比 RD-0105 稍差。

> [!TIP]
> 「餐盘」背面有一个连接节点，你可以用它把发动机与燃料贮箱平齐地连接。

<img alt="待补" src="https://github.com/user-attachments/assets/4cb8046d-183d-452c-8008-d5e3920b4645" />

给非高压贮箱加满 RD-0105 的燃料。

## RCS

我们需要 RCS 推力器组来在轨道上给飞行器定向。为此，你要让推力器组使用 HTP 燃料类型，并选用可用的最小尺寸（28/45 N 级）。

RCS 推力器组的安装方式有很多种，但我会选择底部两个、顶部两个，顶部相对底部旋转 90 度，并且它们都位于 RD-0105 游动发动机臂之间空隙的上方。我还会把它们设为五喷口型。

给高压贮箱加满 RCS 用的 HTP 燃料，并把贮箱做得尽可能小。哪怕 10 mm 的长度也够用。

<img alt="待补" src="https://github.com/user-attachments/assets/af25c13d-ac57-4c6f-99a4-34b00ca9f72d" />

## 燃料贮箱

现在，终于可以调整主燃料贮箱的长度了。

考虑到月球进动和燃料蒸发损耗（RD-0105 使用低温燃料），执行地月转移注入（TLI）大约需要 3300 m/s 的 Δv，TLI 就是把我们送往月球的那次点火。调整燃料贮箱长度，直到 MechJeb 的 Δv 读数显示我们拥有这么多 Δv。

<img alt="待补" src="https://github.com/user-attachments/assets/6f8fb8d0-ab48-42e9-934e-ac9d041988b8" />

## 航电

最后来调整航电核心，具体说是近地核心。

目前我们的撞击器质量为 1.440 吨，所以把航电的 `Controllable mass` 提高到 1.5 吨。

<img alt="待补" src="https://github.com/user-attachments/assets/81405d4c-c8a6-4fd8-b249-c0aec844be82" />

这样可行，但现在质量变成了 1.546 吨，Δv 掉到 2919 m/s！与其提高可控质量或加长燃料贮箱，我们先试试减小电池容量。当前的电池太重了；根据经验，只留 2 MJ 电量大概就够了。

<img alt="待补" src="https://github.com/user-attachments/assets/6b62b9c7-e379-42d0-ac97-18d99cb148fe" />

只这一改动就把质量降到 1.377 t，Δv 现在一路涨到 3576 m/s！现在我们该把燃料贮箱缩短。这样做之后撞击器质量为 1.246 t，还可以继续往下调（不过尽量把它设成已经完成工装的质量）。

<img alt="待补" src="https://github.com/user-attachments/assets/10afceb4-df9f-47a4-857e-2f80715f552f" />

至此，火箭中真正属于撞击器的部分就完成了！现在来测试一下，确保它能用。

# 模拟撞击器

> [!IMPORTANT]
> 如果你用的是 LTP 而不是 TIP，请跳过本节，先去看「[从发射台模拟到月球](https://github.com/KSP-RO/RP-1/wiki/First-Lunar-Impactor-Contract#simulating-from-the-pad-to-the-moon)」一节，然后再回到这里。没有 TIP 时，我们只能从发射台起飞，而不能直接从轨道上模拟撞击器，否则就不知道要以什么 LAN 发射。

保存你的设计，然后退出 VAB 回到 KSC。技术上在 VAB 里也能做，但根据经验，如果不先走出 VAB 就会有不少 bug。

在工具栏点击这个图标：

<img alt="待补" src="https://github.com/user-attachments/assets/5fe2aa9e-0d0e-4191-9af4-a811c42ada0c" />

这样就会打开 TIP。它看起来应该是这样：

<img alt="待补" src="https://github.com/user-attachments/assets/9d7e7823-454f-485a-8f4d-49a19132812f" />

在 `Next Window` 按钮旁边应该有一个 `+` 按钮。点开它你会看到更多读数。

<img alt="待补" src="https://github.com/user-attachments/assets/9df45b33-2d1f-4336-b2e1-e5bef98da054" />

最后，把飞行时间设为 3.5 天。3 到 4 天之间都行。飞行时间越长，需要的 Δv 越少。

<img alt="待补" src="https://github.com/user-attachments/assets/ed13d00e-65ee-4108-80cd-33f7ff2e8d09" />

这里有三个我们需要关注的读数：
* 倾角，位于 `Next Window` 旁边的 `In.` 按钮下。如果按钮显示的是 `Az.` 而不是 `In.`，就按它一下。
* LAN。
* 距下一个窗口的时间。

记下这些之后，进入 VAB 模拟这次飞行。确认已启用 `Start in orbit`、已启用 `Circular`，把 `Orbit Altitude (km)` 设为 200，倾角设为你查到的值，LAN 设为你查到的值，`Time` 设为你查到的时间。看起来应该差不多是这样：

<img alt="待补" src="https://github.com/user-attachments/assets/84013f3c-6b14-42d1-8af0-38b656c6b4fc" />

然后点击模拟！如果一切正常，你应该会出现在近地轨道上，轨道面与月球大致相近。

## 执行 TLI

进入轨道后，我们可以按以下流程获得一条撞击轨道。

1. 确认发动机和 RCS 已分级到位、RCS 已开启、天线已展开。
2. 点击工具栏中的图标打开 Principia 窗口。
3. 点击 `Flight plan...`。
4. 点击 `Create flight plan`。
5. 点击 `Add maneuver`。
6. 打开 `Show on navball`。
7. 确认 `Maneuvering frame selection` 设为 Earth-Centered Inertial。
8. 把 `Δv tangent` 设为 TIP 显示的 Δv 读数。
9. 把 `Plan length` 设得足够覆盖整个任务（4 天应该够）。
10. 把 `Plotting frame selection`（在 Principia 主窗口，不要改 `Maneuvering frame selection`）切换到 Moon-Earth Orbit（MEO）。飞行计划窗口应显示 `Maneuver frame differs from plotting frame`。

> [!NOTE]
> 如果你用的是 RSS，它叫 MEO。如果你用的是 Sol，它叫 LEO（Luna-Earth Orbit）。本指南使用 RSS 而不是 Sol，所以会用 MEO。

11. 双击月球，把视角聚焦到它上面。
12. 增大 `t initial` 的值，直到轨道从月球附近经过或直接进入月球。

> [!IMPORTANT]
> 探测器必须撞击月球朝向地球的一面，科学数据才能传回！

13. 打开 MechJeb 的 `Maneuver Planner` 窗口。
14. 确认 `RCS Burn` 已禁用。
15. 点击 `Execute next node`，让 MechJeb 自己干活。

之后你应处于撞向月球的轨道上。不过很有可能你的轨道偏了一点，甚至已经完全不再撞向月球了！如果出现这种情况，就等到有连接时，用 RCS 调整轨道，直到它符合要求。

轨道调整完成后，我们现在应该禁用近地航电。方法是右键点击它，然后在 `Avionics` 分区下按 `Disable Avionics permanently` 按钮。这会让该航电核心失效，我们也就失去了对撞击器的控制。这样做是因为它能省下非常多的电。这也是我们带科学核心的原因：如果只有近地航电，那么撞击器就没有存活的航电核心，天线就会自动关闭！科学核心避免了这一点，让我们能继续运行实验并把数据传回地球。

现在我们要做的只是等撞击器抵达月球并撞上去。在此期间留意电量，确保它不会降得太低。

<img alt="待补" src="https://github.com/user-attachments/assets/b4cd1996-fe10-4225-9b60-241e96c61197" />

# 建造火箭的其余部分

<img alt="待补" src="https://github.com/user-attachments/assets/ace225d1-6eb3-421a-8589-f8e183da7a7c" />

从这里开始，你的火箭具体造成什么样其实无所谓；它只需要把约 1.25t 的撞击器送入近地轨道。这里这个受 Luna-1 启发的火箭设计可以把上面的撞击器送入 200x200 km 的地球轨道，剩下的活由撞击器自己完成。例如，可以把[早期轻型轨道火箭页面](https://github.com/KSP-RO/RP-1/wiki/Early-Light-Orbital-Rocket-Tutorial-(P&LC))里的火箭设计改成 1.25t 的运载能力，这样它就能配我们的撞击器设计。

建造这类火箭有一些通用技巧：

* 尽量少用发动机和航电核心。因为这类部件的[有效成本](https://github.com/KSP-RO/RP-1/wiki/effective-cost-concepts)高得不成比例，会让你的火箭造价更贵。一般来说，火箭的重量对成本没有太大影响。
* 去掉火箭航电核心里的天线。MechJeb 的上升制导并不需要通信连接才能工作。
* 尽可能复用已有的工装。退一步说，至少要保证所用贮箱直径与该类贮箱已有工装的直径相同，因为工装成本的大头就在这里。
  * 就这个特定的火箭设计而言，助推器和芯级贮箱的差异刚好大到：为其中一个做直径工装并不会同时给到另一个，但如果你放一个直径居中的假贮箱并为它做工装，就能同时获得两种贮箱的直径工装。
* 你不必像我这里这样把火箭打扮得漂漂亮亮，不过不这么做也没什么坏处！

# 从发射台模拟到月球

LTP 和 TIP 里都有一个读数，显示下一次月球转移窗口对应的发射窗口。最重要的一点是：无论你用 LTP 还是 TIP，都必须在尽可能接近月球发射窗口的时刻开始发射。它不是你需要进入轨道的时刻，而是你需要发射火箭的时刻。

用我的火箭，发动机从点火到离台大约需要 3 秒，所以我会想在发射窗口前 3 秒点火，但这会随你的火箭设计而变。

一定要用 MechJeb 的上升制导，而不是尝试手动飞行！它可能需要一些调整，但它给出的发射剖面会比你能手动飞出来的任何剖面都更高效。

进入轨道后，你的处境应与「[模拟撞击器](https://github.com/KSP-RO/RP-1/wiki/First-Lunar-Impactor-Contract#simulating-the-impactor)」一节完全相同，执行撞击的步骤也与那里一致。

# 后续步骤

从这一步往后，合乎逻辑的下一步是造一个月球环绕器。显然本指南不会详细讲解如何做月球环绕器，但总体思路非常相似。主要区别是：
* 你显然不会撞上月球。不要瞄准撞击，而是瞄准近距离飞掠，也就是 100 km 的近月点。
* 你在月球附近仍需保持制导（无制导的月球环绕器非常难受）。这意味着我们这里用的双航电技巧行不通，你应该用深空核心而不是近地核心。
* 你需要能在近月点执行逆行制动，这意味着你要么有一台可重启的发动机，要么有第二台入轨发动机。它可以只是一枚固体助推器（SRB）、一台「bee」，或者如果你胆子够大，也可以用可重启的 Agena/AJ-10/RL-10。
* 实验一多，你就需要更大的天线功率，而且需要持续 _长得多_ 的时间。这意味着你要么在实验上省着点，要么装又大又贵的太阳能板，要么——我认为这是最好的选择——研究「Digital Communications」。它会解锁 TL2 天线，带宽提高 1000 倍（你没看错），让你能用小得多的功率拥有一根可用的天线。缺点是空闲功耗高很多，但有功功率低太多了，在月球距离上几乎总是更好。我强烈建议在做月球环绕器之前先拿下这项科技。
* 即便有了那种天线，你仍然会想要太阳能板。我们的撞击器设计用了一块大电池，并假设它撑得过整个任务，但对于环绕器来说这不可行；你需要发电手段。技术上你可以用 RTG，但用太阳能板要便宜得多。记得购买太阳能板升级！
