**[English](Deprecated-Extra-mods)** ｜ **中文** ｜ [中文目录](zh-index)

> [!IMPORTANT]
> 这是额外 Mod 的**已弃用**清单。它是 RO 旧版安装说明的存档。要查看当前页面，请点击[这里](https://github.com/KSP-RO/RP-1/wiki/Extra-Mods-to-Consider)。

如果某个 Mod 没有给出链接，说明它可以通过 CKAN 获取。请记住，在搭建新安装时，只在装好所有 CKAN Mod 之后再添加非 CKAN Mod。如果有链接，就用链接；要么它不在 CKAN 上，要么 CKAN 会给你错误的版本。

本指南跳过所有在[安装 RO/RP-1](https://github.com/KSP-RO/RP-0/wiki/RO-&-RP-1-Express-Installation-for-1.12.3) 时默认安装的 Mod。如果你还没有按照那份指南安装 RO/RP-1，请先完成安装再回到这里。

**注意**：除非另有说明，***所有 Mod 都通过 CKAN 安装***。这样可以确保你拿到尽可能最新的版本，并确保所有依赖都被正确安装。

**注意**：如果你不知道如何安装非 CKAN 的 Mod，[***请阅读这份简明指南***](https://github.com/KSP-RO/RP-0/wiki/How-To-Install-a-Mod-From-Github)！

### 目录

**1. [Principia](#1principia)**

**2. [重要玩法扩展](#2重要玩法扩展)**

**3. [画面与音效美化 Mod](#3-pretty-graphics--sound-mods)**

**4. [其他高质量部件 Mod](#4其他高质量部件-mod)**

* [火箭部件](#Rocket-Parts)
* [杂项部件](#Misc-Parts)

**5. [体验优化 Mod](#5体验优化-mod)**

**6. [黑名单：应避免的 Mod](#6黑名单应避免的-mod)**

*注：这份 Mod 清单是一份供你挑选的菜单，而不是一份必须全部完成的清单。虽然**强烈**推荐安装第 1、2、3 节中的 Mod，但试图同时安装所有东西很可能会造成一团乱麻。*


## §1：Principia
* [Principia](https://github.com/mockingbirdnest/Principia#principia)，*需要手动安装，请查看 README* — 用更完整的 n 体模型取代原版对天体引力的拼接圆锥（patched conics）近似，从而支持拉格朗日点、太阳同步轨道以及质量瘤（mascon）引起的摄动。

  * 强烈建议阅读 Principia 的 wiki（侧边栏有链接）。
  * 由于 Principia 是用 C++ 而不是 C# 写的，你不能像安装其他 GitHub Mod 那样安装它。点击链接，向下滚动到 readme，按下载说明操作。

## §2：重要玩法扩展
* kOS — 用于火箭的脚本工具。功能极其强大，也非常实用。它有详尽的文档（侧边栏有链接）和一个非常乐于助人的 Discord 服务器。
* [Headlines](https://github.com/bongotastic/Headlines/wiki) — 引入声望管理、叙事元素和乘组职业生涯。它会让玩法复杂度显著提升。

## §3：画面与音效美化 Mod
* [Conformal Decals](https://forum.kerbalspaceprogram.com/index.php?/topic/194802-18-111-conformal-decals-028-decals-done-the-right-way/) — 通过着色器贴附的贴花，会贴合其所在部件的表面。强烈推荐，不过它在文字方面有一些（可避免的）已知问题（在对称放置之前，先把你的文字调成你想要的样子）。
* Oinker's Skybox — 让天空变暗、星星变漂亮。需要 TextureReplacer（不是 TextureReplacerReplaced！）。
* [Audio Muffler](https://github.com/SerTheGreat/Audio-Muffler-Redux)，*来自 master 分支* — 让你进入真空时音频逐渐淡出。可能非常占用 CPU。
* Docking Port Sound FX — 为对接添加音效。查看相关帖子以获取替代音效。
* [Real Chatterer](https://forum.kerbalspaceprogram.com/index.php?/topic/183083-real-chatterer-v05-173-real-clips-for-chatterer-0997/)，*需要手动安装 — 来自论坛* — 用真实宇航员执行历史任务时的录音，替换 Chatterer Mod 通常播放的坎巴拉语胡话。需要 Athlonic 的 Chatterer，后者应通过 CKAN 安装。
* [Soundtrack Editor](https://forum.kerbalspaceprogram.com/index.php?/topic/191467-173-18x-soundtrack-editor-forked/) *需要手动安装 — 来自论坛* — 允许你增删游戏中的音乐，并设置播放列表来决定每首歌何时播放。
  * [RedStapler 的音乐包 + 播放列表](https://spacedock.info/mod/2075/Red%20Stapler%27s%20Music%20Melomania%20Mod%20(RSMMM)) 包含大量风格契合的曲目和环境音效，开箱即用。务必阅读并遵循安装说明。使用最新版本的 SpaceTux Libraries（依赖），1.8.x 版本与 1.7.3 兼容。

## §4：其他高质量部件 Mod

### 火箭部件
* [Bluedog Design Bureau](https://forum.kerbalspaceprogram.com/index.php?/topic/122020-1123-bluedog-design-bureau-stockalike-saturn-apollo-and-more-v1102-%D0%BB%D1%83%D0%BD%D0%B0-14may2022/) — 高质量的类原版风格美国火箭、探测器、空间站等。可惜由于体积庞大，它对游戏性能非常不友好，而且其中只有一小部分部件能在 RP-1 下正常工作。
* [Near Future Launch Vehicles](https://forum.kerbalspaceprogram.com/index.php?/topic/155465-most-112x-near-future-technologies-august-26/) — 添加若干高质量发动机模型和流线型 RCS 吊舱。
* [Near Future Propulsion](https://forum.kerbalspaceprogram.com/index.php?/topic/155465-most-112x-near-future-technologies-august-26/) — 添加各种离子、霍尔效应、PIT、MPD 和 VASIMR 发动机。
* [Photon Corp.](https://forum.kerbalspaceprogram.com/index.php?/topic/195598-wip-photon-corp-stockalike-orbital-atk-mod/) — 添加航天飞机可复用固体火箭助推器。
* [Real Scale Boosters](https://forum.kerbalspaceprogram.com/index.php?/topic/130776-12-14-real-scale-boosters-016-2018-03-12/) — 从土星号到现代现实世界火箭的复刻版本。制作精良，也收录了许多美国和印度的火箭。
* Raidernick 的 Mod（US/Soviet Solar Panels、Soviet Probes、US Probes 等）— RN 有非常多忠实复刻现实世界部件的 Mod。不过，RaiderNick 已声明，当他的部件用于生涯模式时不提供支持。与 RP-1 一起安装请谨慎。请注意，目前安装 RN 的 SovietSpacecraft Mod 是获得联盟号／探测号／LOK／LK 的唯一途径。


### 杂项部件
* [Coatl Areospace，即 ProbesPlus！](https://forum.kerbalspaceprogram.com/index.php?/topic/131145-wip-coatl-aerospace-probesplus-dev-thread-beta-10192020-18-110/) — 添加数量适中的实用小型部件，适合探测器和无人着陆器。
* [Hullcam](https://forum.kerbalspaceprogram.com/index.php?/topic/145633-1111-hullcam-vds-continued/) — 允许你把视角锁定在火箭上安装的摄像机，用来拍摄土星五号和 SpaceX 风格的画面。
* [InternalRCS](https://forum.kerbalspaceprogram.com/index.php?/topic/172990-13x-14x-internal-rcs/) — 一个部件包，添加许多小型可配置 RCS 部件，它们与火箭机身齐平安装，类似航天飞机的[轨道机动系统](https://howthingsfly.si.edu/sites/default/files/image-large/Shuttle_front_RCS_lg.jpg)。
* [Near Future Construction](https://forum.kerbalspaceprogram.com/index.php?/topic/155465-most-112x-near-future-technologies-august-26/) — 添加各种受星座计划启发的大型结构部件，用于大型飞船或空间站。
* [Near Future Electrical](https://forum.kerbalspaceprogram.com/index.php?/topic/155465-most-112x-near-future-technologies-august-26/) *需要手动安装* — 添加核反应堆。由于与 Dynamic Battery Storage 冲突，目前必须手动安装。
* [Near Future Exploration](https://forum.kerbalspaceprogram.com/index.php?/topic/155465-most-112x-near-future-technologies-august-26/) — 添加天线和其他探测器部件，包括一些极其巨大的折叠天线。
* [Near Future Solar](https://forum.kerbalspaceprogram.com/index.php?/topic/155465-most-112x-near-future-technologies-august-26/) — 添加大型太阳能板，不过它在很大程度上已被 ROSolar 取代而显得多余。
* [SCANsat](https://forum.kerbalspaceprogram.com/index.php?/topic/72679-1101-scansat-v204-real-scanning-real-science-at-warp-speed-september-9-2020/#:~:text=What%20does%20SCANsat%20do%3F,map%20collection%20(Psycho8890%20onReddit).) — 添加雷达、光学、多光谱及其他观测设备，用于绘制行星的轨道地图。不过，它也会消耗极大量的内存，尤其是可视化地图。应当在 `Gamedata/SCANsat/PluginData/settings.cfg` 中将 `VisibleMapsActive = False` 设为禁用。
* [Shuttle Orbiter Construction Kit](https://forum.kerbalspaceprogram.com/index.php?/topic/186023-111-shuttle-orbiter-construction-kit-stockalike-space-shuttle-orbiter-tubes-v116/) *需要手动安装* — 出自 benjee10 的高质量（但为类原版风格）航天飞机 Mod
* [Space Shuttle System](https://forum.kerbalspaceprogram.com/index.php?/topic/132975-122-space-shuttle-system-new-release-26012017/) *需要手动安装* — 出自 DECQ 的高质量、照片级写实航天飞机 Mod。已过时，但在 KSP 1.12.3 上仍能正常工作

## §5：体验优化 Mod
* BetterBurnTime — 增加了一组实用的附加功能，例如：到目标飞船最近接近点的时间、机动点火时长（对推重比低且还剩一些燃料的级尤其有用）、撞上某颗行星大气层的时间、对无大气天体撞击的粗略估计、地球同步轨道与你所在轨道的差值等等。
* Editor Extensions Redux — 提供更多对称选项、更精细的部件角度控制，以及其他 VAB/SPH 体验优化功能。
* Historian — 为你的截图添加信息丰富且与 RO 集成的 HUD／信息栏。可配置性很高。
* HyperEdit — 与原版相同，适合测试、调试，以及在偶尔遭遇 Kraken 袭击时拯救自己。
* Janitors Closet — 装了部件 Mod 之后，RO 和 RP-1 会有非常多的部件。用它来清理你的 VAB 和 SPH，让建造飞行器更轻松。用 Alt+click 隐藏特定部件，例如在 VAB 中隐藏所有螺旋桨发动机。
* Kerbal Alarm Clock — 与 KCT 及若干 RP-1 功能集成，在闹钟触发时停止时间加速。深空任务几乎必备。
* Kerbal Engineer Redux — 获取飞行器上所有重要的读数。dV 计算不如 MechJeb 可靠，但 KER 为 VAB 增加了许多实用的叠加显示。
* Kronal Vessel Viewer — 为你的火箭生成清晰的正交投影图像。你可能需要调整 DirectX 设置才能让它正常工作。
* NavHud — 全屏导航球叠加层。对调整飞机对准跑道着陆很有帮助，也带有对接用的对齐指示器。
* Precise Node — 在放置机动节点时增加一个 UI，可进行精确到百分之一的更精细的节点设置。KSP 自带类似功能，但你也许更喜欢这个。
* Project Manager — 自动为你的任务编号，并相应重命名飞行器。（注意：这会破坏 MechJeb 的逐飞行器设置）
* Semi-Saturable Reaction Wheels — 让反作用轮表现得更真实一些：如果在一个轴向上使用过度，它们会饱和。
* Texture Replacer — 允许更换坎巴拉人的皮肤和宇航服贴图，也是上文所述自定义星空盒贴图所必需的。
* WASD Editor Camera — 一种在 VAB 和 SPH 中移动视角的非常不同的方式，但能让制作大型复杂飞行器轻松得多。
* Waypoint Manager — 在飞行中显示航点，并可创建自定义航点。
* Werner Checklist Continued — 为 VAB 添加一个检查清单，可检测特定部件是否在你的飞行器上，还添加了一份飞行前检查清单，你在发射台上和飞行中都能访问。它帮你记住在发射前把某些部件加到飞行器上，例如太阳能板、RCS、降落伞和其他部件，从而避免不得不回退或取消发射。RP1 配置可以检查例如你的航天器载荷是否足以完成你打算做的合同。RP1 配置已设定为与 RA、RT 和 ROKerbalism 配合工作。通过 CKAN 或论坛页面下载该 Mod，并从[这里](https://github.com/RurouniDonut/KSP-RP1-Werner-Checklist-Config)的 release 或 master 分支安装 RP1 配置。

   *注：不要把 Precise Node 和 Principia 一起安装。Principia 完全取代了这个 Mod 的功能。*

## §6：黑名单：应避免的 Mod
以下是一份 Mod 清单，尽管它们常被推荐用于 RSS/RO/RP-1（甚至 CKAN 也会推荐），但你也许最终并不想安装它们。

* RSSRunwayFix — 一个很棒的 Mod，但现在已经不需要安装了！它已被整合进 RSS。
* SCANsat — SCANsat 在 v20.x 中加入的「可视化地图」功能在配合 RSS 使用时消耗极大量内存（常常超过 32 GB）。如果你在用 SCANsat，应当前往 Gamedata/SCANsat/PluginData/Settings.cfg，把 `VisibleMapsActive` 设为 `false` 来禁用可视化地图。
* SSTU — 在任何情况下都不要考虑使用 SSTU。它根本无法与 RP-1 配合工作，也永远不会。ROTanks 提供了你所需要的一部分功能。
* Stage Recovery — 破坏前期平衡、刷满你的日志、还会增加卡顿。别用它。
* Textures Unlimited Recolor Depot (TURD) — 在 RP-1 中基本没用，因为你主要会用 Ven's 或 SXT 的部件，而这个 Mod 不会影响它们。如果你在用 ReStock，它则完全无用。不算硬性拉黑，但通常不值得多出的加载时间。
* KRASH — 模拟功能现在由 RP-1 处理
* Kerbal Engineer Redux — KER 中 RCS 计算的一些 bug 会导致它偶尔引发崩溃。由于没有正确处理 RealFuels 的一些特性，它报告的 delta-V 也略有偏差。

