**[English](Extra-Mods-to-Consider)** ｜ **中文** ｜ [中文目录](zh-index)

本指南略过了在[安装 RO/RP-1](https://github.com/KSP-RO/RP-1/wiki/RO-&-RP-1-Express-Installation-for-1.12.5)时默认安装的大部分 Mod。如果你还没有按照该指南安装 RO/RP-1，请先完成安装，再回到这里。

_**基础安装已经包含游玩 RP-1 所需的一切，所以在你向外扩展之前，请先用这些 Mod 玩一两个生涯（除非你已经熟悉 Principia；那样的话，可以只把 Principia 作为额外 Mod 装上）。**_

说真的！如果你盯着科技树的末端，纳闷为什么这么多科技节点是空的，那是因为**<u>大多数玩家根本到不了那里</u>**！初次游玩的玩家通常要花大约一年现实时间才能走到载人登月这一步，即使是对最[有经验的速通玩家](https://discord.com/channels/319857228905447436/1409180008899018872/1492971353282969752)来说，也仍然需要好几个月。装上一堆直到游玩一年后才可能用到的 Mod，只会把你的时间浪费在加载界面上。

**注意**：
* 如果你使用了快速安装（Express Install）并下载了它要求/推荐的 Mod，其中一些可能已经在你的安装里了，请不要重复下载同一个 Mod！
* 除非另有说明，***请通过 CKAN 安装所有 Mod***。这样可以确保你拿到尽可能最新的版本，并且所有依赖都正确安装。
  * 其中一些 Mod 无法通过 CKAN 安装。如果你不知道如何安装非 CKAN Mod，请[***阅读这份简明指南***](https://github.com/KSP-RO/RP-1/wiki/How-To-Install-a-Mod-From-Github)！请记住，在搭建新安装时，要等所有 CKAN Mod 装完之后再添加非 CKAN Mod。

### 目录

**1. [Principia](#1principia)**

**2. [主要玩法扩展](#2主要玩法扩展)**

**3. [美化图形与音效 Mod](#3-pretty-graphics--sound-mods)**

**4. [其他高质量部件 Mod](#4其他高质量部件-mod)**

* [火箭部件](#Rocket-Parts)
* [杂项部件](#Misc-Parts)

**5. [体验优化 Mod](#5体验优化-mod)**

* [外部工具](#External-Tools)

**6. [黑名单：应避免的 Mod](#6黑名单应避免的-mod)**

**7. [未列出的 Mod](#7未列出的-mod)**

* [RO](#RO)
* [RP-1](#RP-1)

*注意：这份 Mod 清单是让你当作菜单来挑的，不是一份待办清单。试图一次性全部安装很可能会搞得一团糟。*


## §1：Principia
* [Principia](https://github.com/mockingbirdnest/Principia#principia)，*需要手动安装，请查看 README*——用更完善的 n 体模型取代原版对天体引力的圆锥曲线拼接近似，从而支持拉格朗日点、太阳同步轨道，以及由质量瘤（mascon）引起的摄动。

  * 强烈建议阅读 Principia 的 wiki（链接在侧边栏）。
  * 由于 Principia 的作者没有把 Mod 发布到 GitHub 的 Releases 页面，你无法像其他 GitHub Mod 那样安装它。点击链接，向下滚动到 readme，按照其中的下载说明操作。
  * 安装 Principia 后，大偏心率轨道和行星际轨道很可能会发生变化，请留意。

## §2：主要玩法扩展
* [kOS](https://forum.kerbalspaceprogram.com/index.php?/topic/165628-ksp-112x-kos-v1400-kos-scriptable-autopilot-system/)——为你的火箭提供脚本工具。极其强大，也非常实用。有详尽的文档（链接在侧边栏）和一个非常乐于助人的 Discord 服务器。
* [RSS Origin](https://github.com/CharonSSS/RSS-Origin/wiki/Installation-Guide)——一组都会修改 RSS 的 Mod。其中的「CelestialsPack」可以为 RSS 增加数百个新天体。**请先读它们的 Wiki，因为在下载之前有相当多的警告需要你了解。**
* [Sol](https://github.com/RSS-Reborn/Sol-Configs/wiki)——RSS 的替代品，画面更好，并且带有 Blackrack 的（付费）体积云配置。不要在存档进行到一半时安装它，也不要在 RSS/RO 服务器里提关于它的问题。（请改到 [ballisticfox 的服务器](https://discord.gg/H6JMRyPxpT)提问）
* [Test Lite](https://forum.kerbalspaceprogram.com/index.php?/topic/182244-*)——**由于平衡性原因，不推荐在 RP-1 中使用，但它仍然兼容**。Test Flight 的轻量级**替代品**（<u>如果使用 Test Lite，必须卸载 Test Flight</u>），最出名的是它的「确定性模式」（Deterministic Mode）：该模式取消发动机故障的随机概率，改为在额定燃烧时间加 5 秒时立即故障。如果你被 Test Flight 的随机性搞得很烦躁，这个模式会很有用。

## §3：美化图形与音效 Mod
* CanaveralPads——这个 Mod 为卡纳维拉尔角周边地区添加了许多历史上和现代真实的发射场。它也包含在高画质快速安装（High Graphics Express Install）中。
* [Chatterer](https://forum.kerbalspaceprogram.com/topic/83290-112x-chatterer-v0999-keep-talking-20-mar-2020/)/[Chatterer Extended](https://forum.kerbalspaceprogram.com/topic/160545-142-chatterer-extended-more-kerbalized-chatter-for-chatterer-v06/)——为你的任务添加真实的哔哔声和 SSTV 环境噪声，如果船上有 Kerbal，还会加上毫无意义的闲聊。
* [Custom Parachute Message](https://forum.kerbalspaceprogram.com/topic/200770-112x-custom-parachute-message-encode-message-to-your-parachute-just-like-perseverance-v101/)——为所有 RealChute 部件（Stack Chute 除外）添加[毅力号](https://en.wikipedia.org/wiki/Mars_2020)的降落伞着色器，并允许你用文字、坐标和颜色自定义降落伞。
* [Deferred](https://github.com/LGhassen/Deferred)——这个 Mod 为 KSP 添加延迟渲染（deferred rendering）支持。延迟渲染将几何体渲染与光照解耦，从而可以使用更现代的光照技术，并在多光源下获得更好的光照性能。这些改进带来了更真实的金属质感、环境光遮蔽和原生的行星反照（planetshine）。
* [Docking Port Sound FX](https://forum.kerbalspaceprogram.com/index.php?/topic/113390-112x-docking-sounds-v2113-1302023/)——为对接添加音效。该帖子里还包含替代音效。
* [Pood's Milky Way Skybox](https://forum.kerbalspaceprogram.com/topic/169919-13-112-poods-skyboxes-v130-17th-jan-2019/)——Poodmund 制作的三个天空盒之一，这一个非常接近真实的夜空。
* [RP-1 TechTree Kompacted](https://forum.kerbalspaceprogram.com/topic/220632-1125-rp-1-techtree-kompacted-15-can-be-added-and-removed-from-save-game/)——一个在视觉上重新排列 RP-1 科技树并添加颜色使其更易读的 Mod，但不改变获得这些科技的实际顺序。
* [TUFX](https://forum.kerbalspaceprogram.com/topic/192212-19x-tufx-post-processing/)——一个后期处理 Mod，允许你为游戏应用多种效果，让游戏呈现电影感、照片写实感甚至卡通风格。该 Mod 自带默认配置，但你也可以轻松安装其他配置或创建自己的配置。

## §4：其他高质量部件 Mod

### 火箭部件
尽管 ROEngines 几乎能提供你在 RP-1 生涯中想要的所有发动机，这里还是有几个提供新选择的 Mod。请务必注意，这些 Mod 几乎都只在中后期（1970 年之后）才有意义，所以如果你玩的是 RP-1 而不是 RO，等一等再安装它们或许是合理的。
* [Cryo Engines](https://forum.kerbalspaceprogram.com/index.php?/topic/106089-112x-cryogenic-engines-liquid-hydrogen-and-methane-rockets-jan-22-2022/)——这个 Mod 包包含许多现役和近未来的甲烷/液氢发动机，例如 Vulcain 2、LE-9、RL-60、STBE-3、Raptor 和 Avio M10。
* [Kerbal Atomics](https://forum.kerbalspaceprogram.com/index.php?/topic/130503-112x-kerbal-atomics-fancy-nuclear-engines-january-22%C2%A02022/)——虽然配置并不完整，这个 Mod 包提供了一些更奇特的核热火箭（NTR）选项，例如液态堆芯 NTR 和低压 NTR。
* [Kerwis Chinese Aerospace Pack](https://forum.kerbalspaceprogram.com/topic/205073-18x-112x-kerwis-chinese-aerospace-pack-relastic-chinese-spacecraft-and-launch-vehicles-v111wip/)——一个小巧但质量非常高的 Mod 包，包含长征系列火箭的发动机。
* [Near Future Launch Vehicles](https://forum.kerbalspaceprogram.com/index.php?/topic/155465-most-112x-near-future-technologies-august-26/)——虽然配置并不完整，这个 Mod 包提供了许多现代助推级发动机，例如 RD-701/704、AR-1、RS-84、STBE-1 和 TR-107。
* [Near Future Propulsion](https://forum.kerbalspaceprogram.com/index.php?/topic/155465-most-112x-near-future-technologies-august-26/)——这个 Mod 包包含种类繁多的离子发动机。
* [ROEngines Extended](https://github.com/Capkirk123/ROEngines-Extended)——一个简单粗暴的 Mod，克隆现有的 ROEngines 部件来造出一些更冷门的发动机，包括 AR-22、RD-263、RL-200、RS-44 和 RS-76。
* [Rocket Motor Menagerie](https://forum.kerbalspaceprogram.com/topic/202266-112x-rocket-motor-menagerie-v110-stockalike-engine-pack/)——这个 Mod 包含相当数量的 RS-25 变体和其他类似的富燃分级燃烧（FRSC）发动机。
* [Stockish Project Orion](https://forum.kerbalspaceprogram.com/topic/192855-18x-111x-stockish-project-orion-v182-update-12292020/)，*需要手动安装*——Ol' Boom Boom。为美国空军的 Orion 计划和 Medusa 推进器添加部件。

### 杂项部件
各种高质量部件 Mod，为你的 RP-1 生涯提供独特的部件。
* [Hullcam](https://forum.kerbalspaceprogram.com/index.php?/topic/145633-1111-hullcam-vds-continued/)——允许你把视角固定到安装在火箭上的摄像机，拍出 Saturn V 和 SpaceX 风格的镜头。
* [InternalRCS](https://forum.kerbalspaceprogram.com/index.php?/topic/172990-13x-14x-internal-rcs/)——一个添加若干小型可配置 RCS 部件的包，这些部件支持深度遮罩（depth mask），因此能像航天飞机的[轨道机动系统](https://howthingsfly.si.edu/sites/default/files/image-large/Shuttle_front_RCS_lg.jpg)那样与箭体外表面齐平安装。（ROEngines 的 Modular RCS 中的一些模型（尤其是来自 Restock 的那些）也能做到同样的事）
* [Kerbal Foundries2](https://forum.kerbalspaceprogram.com/topic/155056-18x-kerbal-foundries-continued-tracks-wheels-and-gear/)——为飞机添加更多起落架（主要是轮子）。
* [Near Future Aeronautics](https://forum.kerbalspaceprogram.com/index.php?/topic/155465-most-112x-near-future-technologies-august-26/)——添加喷气发动机，既有非常大的也有非常小的，包括 GE4 和可展开的垂直起降升力喷气发动机。
* [Near Future Construction](https://forum.kerbalspaceprogram.com/index.php?/topic/155465-most-112x-near-future-technologies-august-26/)——添加各种受星座计划启发的大型结构部件，用于大型飞船或空间站。
* [Near Future Electrical](https://forum.kerbalspaceprogram.com/index.php?/topic/155465-most-112x-near-future-technologies-august-26/)——添加核反应堆。最好与 [Kerbalism System Heat](https://github.com/judicator/KerbalismSystemHeat) 搭配，以便用 System Heat 获得好得多的热管理。
* [Near Future Exploration](https://forum.kerbalspaceprogram.com/index.php?/topic/155465-most-112x-near-future-technologies-august-26/)——添加天线和其他探测器部件，包括一些极大的可折叠天线。
* [Near Future Solar](https://forum.kerbalspaceprogram.com/index.php?/topic/155465-most-112x-near-future-technologies-august-26/)——添加大型太阳能板；如果安装了 ROSolar，它会使用这里的模型。
* [Shuttle Orbiter Construction Kit](https://forum.kerbalspaceprogram.com/index.php?/topic/186023-111-shuttle-orbiter-construction-kit-stockalike-space-shuttle-orbiter-tubes-v116/)——来自 benjee10 的高质量（但风格接近原版）航天飞机 Mod。
* [Space Shuttle System](https://forum.kerbalspaceprogram.com/index.php?/topic/132975-122-space-shuttle-system-new-release-26012017/)，*需要手动安装*——来自 DECQ 的高质量、照片级写实航天飞机 Mod。虽已过时，但在 KSP 1.12.3 上仍能正常工作。
* [Buran Energia Mod](https://forum.kerbalspaceprogram.com/index.php?/topic/199703-18-112x-buran-energia-fully-usable-21-rssro-compatible/)——来自 DECQ 和 Alcentar 的高质量、照片级写实的暴风雪号（Buran）与能源号（Energia）Mod。
* [Soviet Spacecraft](https://forum.kerbalspaceprogram.com/index.php?/topic/133579-18x-112x-soviet-spacecraft-soyuzvostokvoskhodloklkparom-8-26-21/)——包含大部分苏联航天器，包括 Vostok、Voskhod、Soyuz 7k-OK、LOK 和 T，以及 TKS/VA。
* [Salyut Stations](https://forum.kerbalspaceprogram.com/index.php?/topic/79732-18x-112x-salyut-stations-salyutalmaz-8-26-21/)——包含苏联礼炮号/金刚石号（Salyut/Almaz）空间站的部件。
* [Stockalike Station Parts Expansion Redux (SSPX)](https://forum.kerbalspaceprogram.com/index.php?/topic/170211-*)——添加许多高质量、可自定义的空间站部件，从早期空间站舱段一直延伸到温室和离心舱。

## §5：体验优化 Mod
* [Advanced Fly-By-Wire](https://forum.kerbalspaceprogram.com/topic/175359-112x-afbw-revived-joystick-controller-mod/)——添加一个界面来改进 KSP 的控制器处理，并允许在飞行中重新映射控制。对手柄、摇杆和 HOTAS 用户很有用。
* [Docking Port Alignment Indicator](https://forum.kerbalspaceprogram.com/index.php?/topic/40423-181-docking-port-alignment-indicator-version-685-updated-121419/)——添加一个摄像机，显示相对于目标对接口的速度（前后和左右）和角度，让对接变得容易得多。
* [Editor Extensions Redux](https://forum.kerbalspaceprogram.com/index.php?/topic/127378-112x-editor-extensions-redux-released-with-selectroot-merge-stripsymmetry-nooffsetlimits/#comment-2314915)——提供更多对称选项、更精细的部件角度控制，以及其他 VAB/SPH 体验优化功能。
* [Historian Expanded](https://forum.kerbalspaceprogram.com/index.php?/topic/138848-181-historian-expanded/)——为你的截图添加信息丰富且与 RO 集成的 HUD/信息栏。高度可配置。
* [HyperEdit](https://forum.kerbalspaceprogram.com/index.php?/topic/34785-112-hyperedit-v158-july-10-2018-cheat-teleporter-orbitplanet-editor-more/)——与原版相同，适合测试、调试，以及在偶尔遭遇 Kraken 袭击时自救。
* [Kerbal Alarm Clock](https://forum.kerbalspaceprogram.com/index.php?/topic/22809-112x-kerbal-alarm-clock-v31300-april-10/)——与 RP-1 的若干功能集成，可在闹钟触发时停止时间加速。深空任务几乎必备。同时下载 [Stock Alarm Clock Disabler](https://forum.kerbalspaceprogram.com/topic/219015-112x-stock-alarm-clock-disabler/) 来去掉杂乱可能也有帮助。
* [Kerbal Engineer Redux](https://forum.kerbalspaceprogram.com/topic/17833-130-kerbal-engineer-redux-1130-2017-05-28/)——自 1.1.9.5 版本起，KER 已兼容 RP-1。这个 Mod 与 MechJeb 类似，但它的 UI 更小，可以显示有用的信息。它可能略微错误地报告 Δv。（有待确认）
* [Kerbal Wind](https://forum.kerbalspaceprogram.com/topic/195587-1123-kerbal-wind-continued/)——模拟风和湍流，在驾驶飞机时对追求真实感特别有用。
* [Kronal Vessel Viewer Continued](https://forum.kerbalspaceprogram.com/index.php?/topic/190989-18x-19x-kronal-vessel-viewer-kvv-011-a-mod-of-a-different-color-02020-mar-14/)——生成火箭清晰的正交投影图。你可能需要调整 DirectX 设置才能让它正常工作。
* [KSP Resonant Orbit Calculator](https://forum.kerbalspaceprogram.com/topic/177833-112x-ksp-resonant-orbit-calculator/)——一个简便的计算器，用来确定在一定数量的等间距卫星之间保持连续视线所需的轨道大小。适用于所有行星。
* [Lunar Transfer Planner](https://github.com/KSP-RO/LunarTransferPlanner)——极大地简化了规划何时发射月球任务的过程，对 Principia 来说几乎必备。
* [NavHud](https://forum.kerbalspaceprogram.com/index.php?/topic/167039-112x-navhud-renewed/)——全屏导航球叠加层。在把飞机对准跑道着陆、确认太阳能板朝向正确，以及利用其自带的对齐指示器对接飞行器时都非常有帮助。
* MechJeb Dev——一个更新幅度很大的 MechJeb 版本，带有新功能；由于仍处于不稳定开发中，通常无法在 CKAN 上获取。可以在 CKAN 中依次进入「Settings」、「CKAN settings」，在「Metadata Repositories」下点击「New」，点击「MechJeb2-dev」，点击「Add」，然后重新加载 CKAN 并搜索「MechJeb2-dev」来获取它。
* [Precise Maneuver by Morse](https://forum.kerbalspaceprogram.com/index.php?/topic/207261-*/)——提供一个改进的 GUI，用来微调你的机动节点。
* [TAC Fuel Balancer](https://forum.kerbalspaceprogram.com/topic/186526-112x-tac-fuel-balancer/)——这个 Mod 让你可以轻松在燃料储罐之间转移燃料，并在各储罐之间平衡燃料。
* [Time Control](https://forum.kerbalspaceprogram.com/topic/143763-112-time-control-211/)——机制与 Better Time Warp 类似，但还允许你暂停物理并慢动作播放。
* [The Janitor's Closet](https://forum.kerbalspaceprogram.com/topic/147463-112x-end-your-parts-list-nightmare-introducing-the-janitors-closet/)——对在 VAB/SPH 中隐藏你不想再使用的部件非常有用。
* [Trajectories](https://forum.kerbalspaceprogram.com/index.php?/topic/162324-131-181)——一个有用的 Mod，可以预测你在任意天体上的落点，甚至能考虑大气阻力、升力和阻力。与 Principia 基本兼容。
* Transfer Window Planner Fork——Nazfib 的 TWP 分支，允许你计算从非赤道轨道到其他行星的转移。在 RSS 中进行行星际机动几乎必备。
* [Transfer Window Planner 2](https://github.com/Nazfib/TransferWindowPlanner2)——Nazfib 对 TWP 的延续，比原版更精确，UI 也是新的。需要 MechJeb 2.15+。
* [VAB Organizer](https://forum.kerbalspaceprogram.com/topic/226604-1125-vab-organizer-rp-1-configs-v103/)——配合 [RP-1 Configs](https://forum.kerbalspaceprogram.com/topic/226604-1125-vab-organizer-rp-1-configs-v101-the-solid-update/) 使用。在 VAB 部件列表中添加子分类标题（例如发动机类型、原产国、储罐类型）
* [Waypoint Manager](https://forum.kerbalspaceprogram.com/index.php?/topic/194876-112x-waypoint-manager-new-dependency-added/)——在飞行中显示航点并创建自定义航点。对其他天体和地球上的定点着陆至关重要。
* [WASD Editor Camera Continued](https://forum.kerbalspaceprogram.com/index.php?/topic/121386-112x-wasd-editor-camera-continued-new-dependencies/#comment-2190864)——一种非常不同的 VAB 和 SPH 视角移动方式，但能让制作大型复杂飞行器容易得多。
* [Wernher Checklist Continued](https://forum.kerbalspaceprogram.com/index.php?/topic/157192-112x-werner-checker-continued-customizable-editor-pre-flight-checklist/)——为 VAB 添加一个检查清单，在发射前检测某些部件（太阳能板、RCS、降落伞、载荷等）是否在你的飞行器上，还添加了一个可在发射台上和飞行中访问的飞行前检查清单。有助于避免因一个失误而取消发射、不得不退回 VAB。

### 外部工具
* [KMAT](https://github.com/Zange10/KMAT)——一个相当新的基于 C 的引力助推计算器。
* [KSP MGA Planner](https://nmisyats.github.io/KSP-MGA-Planner/)——在线引力助推计算器，可能较慢。
* [KSPTOT](https://github.com/Arrowstar/ksptot)——非常得力（但体积大、速度也相当慢）的引力助推计算器，以及其它任务规划功能。
* [orbital-math.com](https://orbital-math.com/)——前身为 rocketreference.com，这个由 RP-1 开发者 Pap1723 维护的网站包含若干针对各种轨道公式和场景的计算器。

## §6：黑名单：应避免的 Mod
下面这些 Mod 虽然常被推荐用于 RSS/RO/RP-1（甚至 CKAN 也会推荐），但你可能最终还是不该安装它们。

* Actual Sites: Airports——一个很酷的 Mod，在整个地球添加了 600 条跑道。遗憾的是，由于不明原因，它会持续导致[极度卡顿](https://discord.com/channels/319857228905447436/512556137380315139/1424314865857597443) [在 SPH 中](https://discord.com/channels/319857228905447436/512556137380315139/1508711153298051144)。这些跑道也没有配套的 KSC，因此相比你 KSC 所在地的跑道，它们缺少一些 RP-1 功能。
* BDB——安装后似乎会造成大量 B9PartSwitch 错误。各种 RO Mod 都包含许多带自定义配置的 BDB 模型，所以反正你只会少几个部件。
* SCANsat——与 RSS 一起使用时，SCANsat v20.x 会消耗极大量的内存（常常超过 32 GB）。如果你在使用 SCANsat，应该通过前往 Gamedata/SCANsat/PluginData/Settings.cfg 把 `VisibleMapsActive` 设为 `false` 来禁用可视地图，这有助于降低内存占用。*在 SCANsat [v22](https://github.com/KSPModStewards/SCANsat/releases/tag/v22.0) 之后这可能已不再成立，需要更多测试。*
* Shadow Space Technologies Unlimited (SSTU)——在任何情况下都不要考虑使用 SSTU。它根本不能在 RP-1 下工作，将来也不会。ROTanks 提供了你想要的部分功能。
* Flight Manager for Reusable Stages (FMRS)/Booster Guidance——会破坏 RP-1 的游戏平衡，因为现实中直到 80 年代有了航天飞机才实现这一能力。在 RO 中使用没问题。
* Stage Recovery——像 FMRS 一样破坏游戏平衡，而且还会刷爆日志并增加卡顿。别用。
* Textures Unlimited Recolor Depot (TURD)——在 RP-1 中基本没用，因为你主要会用 Ven's 或 SXT 的部件，而这个 Mod 并不涉及它们。如果你在使用 ReStock，则完全无用。不算硬性拉黑，但通常不值得多花那些加载时间。
* KRASH——模拟功能现在由 RP-1 处理。
* Rocket Sound Enhancement——未针对 RO 配置，并且会与 ROWaterfall 冲突，导致 MM 报错。
* Engine Lighting Relit——未针对 RO 配置，并会用错误信息刷爆日志。
* Deadly Reentry——不需要，且可能破坏游戏物理。

## §7：未列出的 Mod
这些文件夹和文件包含几乎所有与 RO 和/或 RP-1 兼容的 Mod 的配置。只有在你想查看某个正在考虑的 Mod 是否具有（某种程度的）兼容性时才应使用这些列表，而不要把它当作给存档添加新 Mod 的清单，因为其中许多 Mod 只配置了少数几个部件。

### RO

注意：某个 Mod 有 RO 配置，并不意味着它有 RP-1 配置。

[RO 依赖 Mod](https://github.com/KSP-RO/RealismOverhaul/tree/master/GameData/RealismOverhaul/RO_DependentMods)

[RO 推荐 Mod](https://github.com/KSP-RO/RealismOverhaul/tree/master/GameData/RealismOverhaul/RO_RecommendedMods)

[RO 建议 Mod](https://github.com/KSP-RO/RealismOverhaul/tree/master/GameData/RealismOverhaul/RO_SuggestedMods)

### RP-1

注意：某个 Mod 有 RP-1 配置，并不意味着它有 RO 配置。

[科技树部件浏览器数据](https://github.com/KSP-RO/RP-1/tree/master/Source/Tech%20Tree/Parts%20Browser/data)

[RP-1 科技树发动机](https://github.com/KSP-RO/RP-1/blob/master/GameData/RP-1/Tree/TREE-Engines.cfg)

[RP-1 科技树部件](https://github.com/KSP-RO/RP-1/blob/master/GameData/RP-1/Tree/TREE-Parts.cfg)

[RP-1 科技子配置](https://github.com/KSP-RO/RP-1/blob/master/GameData/RP-1/Tree/TREE-SubConfigs.cfg)
