**[English](RSSVE-Installation-Instructions)** ｜ **中文** ｜ [中文目录](zh-index)

忽略本页；请前往 https://github.com/KSP-RO/RSSVE/wiki/Installation-Guide

TODO：将来某天删掉这个页面。现在先不动，某处可能还有指向它的链接

**注意**：你知道怎么从 github 安装 Mod 吗？如果不知道，你的日子会很难过。请[先读这个](https://github.com/KSP-RO/RP-0/wiki/How-To-Install-a-Mod-From-Github)。RSSVE 不支持用 CKAN 安装。所有必需的 Mod 都 _必须_ 手动安装并管理。

## 安装依赖

假设你已经装好了 Real Solar System；请 _按照本文底部的 Mod 版本表_ 下载并安装以下必需的 Mod：
* [Module Manager](https://ksp.sarbian.com/jenkins/job/ModuleManager)，1.6.1 的玩家请用 4.0.3 版，否则请查阅下表。
  * _注意：你只需要那个 .dll，不需要整个文件夹。_
* [Environmental Visual Enhancements](https://github.com/WazWaz/EnvironmentalVisualEnhancements/releases)，1.6.1 的玩家请用 1.4.2-2 版，否则请查阅下表。
   * _注意：只需要 EnvironmentalVisualEnhancements-X.Y.Z.W.zip。_
* [Scatterer](http://spacedock.info/mod/141/scatterer)，1.6.1 请用 0.0540 版，你懂的。

_注意：即使没有列出兼容的 KSP 版本，只要你安装并正常跑起了最低要求的依赖（Kopernicus、Module Manager、EVE 和 RSS），也是可以安装并使用 RSSVE 的。_

### 安装可选 Mod：
RSSVE 的可选（但推荐）Mod 包括：

_注意：这份列表对 1.6.1 可能已经过时。若是如此，最好参考[我们的官方建议](https://github.com/KSP-RO/RP-0/wiki/Recommended-Extra-Mods/#5-pretty-graphics--sound-mods)。_

* [Community Terrain Textures Pack](https://github.com/Galileo88/Community-Terrain-Texture-Pack/releases)
* [Distant Object Enhancement](https://github.com/MOARdV/DistantObject/releases)
* [Flare Replacer](https://github.com/Galileo88/FlareReplacer/releases)
* [PlanetShine](https://kerbal.curseforge.com/projects/planetshine)
* [Texture Replacer](https://github.com/ducakar/TextureReplacer/releases)（配合 [Galenmacil 的 RSS Galaxy Skybox](https://forum.kerbalspaceprogram.com/index.php?showtopic=166476) 使用）
* [VaNnadin 的 16K RSS Texture Pack](https://spacedock.info/mod/1357/VaNnadin%27s%2016K%20RSS%20texture%20pack)

## 安装 RSSVE

下载 [Real Solar System Visual Enhancements](🚧 FIXME: dead link! 🚧)(https://github.com/PhineasFreak/RSSVE/tags)，如果你在 1.6.1，请用 1.6.1-RC1 版，否则请查阅下表。

[RSSVE 已被弃养；目前暂时用这个分支应付即可](https://github.com/jrodrigv/RSSVE/releases)

## 确认安装

正如你读[这份操作指南](https://github.com/KSP-RO/RP-0/wiki/How-To-Install-a-Mod-From-Github)时已经知道的，你需要解压 zip 文件，找到「RSSVE」文件夹，然后把它复制到 KSP 的 GameData 文件夹里面。

_注意：不要把「RSSVE-X.Y.Z-RC1」文件夹放进 GameData 目录。你要的是「RSSVE」文件夹。可能需要翻找一下才能找到它。_

确保你最终的安装目录结构像下面这样（再加上你安装的其他 Mod）：

    + GameData/
        - EnvironmentalVisualEnhancements
        - Kopernicus
        - ModularFlightIntegrator
        - RealSolarSystem
        - RSS-Textures
        - RSSVE
        - Scatterer
        - Squad
        * ModuleManager.X.Y.Z.dll

_注意：如果你是升级安装，那么必须彻底删除你已安装的所有旧版 RSSVE。_

## 选择纹理
在你新建的 /GameData/RSSVE/Textures/MainTextures 文件夹里，应该有一些文件夹，其中大多数以 _LR 或 _HR 结尾。它应该像这样：

    + GameData/
        + RSSVE/
             + Textures/
                  + MainTextures/
                       - EarthAuroras_LR
                       - EarthCities_LR
                       - EarthClouds_HR
                       - EarthClouds_LR
                       - JupiterClouds_HR
                       - JupiterClouds_LR
                       - MarsClouds_HR
                       - MarsClouds_LR
                       - Misc
                       - NeptuneClouds_LR
                       - SaturnClouds_LR
                       - VenusClouds_HR
                       - VenusClouds_LR

你需要重命名所有文件夹，让它们末尾不再带 _LR 或 _HR。根据你的计算机硬件，你可以选择保留低分辨率（LR，4K 与 8K 纹理）或高分辨率（H，16K 与 32K 纹理）云层包。删掉你不想要的那些。

_注意：高分辨率云层包至少需要 16 GB 系统内存和 4 GB 显存，并且目前只适用于地球和木星。_

做完之后，它应该像这样：

    + GameData/
        + RSSVE/
             + Textures/
                  + MainTextures/
                       - EarthAuroras
                       - EarthCities
                       - EarthClouds
                       - JupiterClouds
                       - MarsClouds
                       - Misc
                       - NeptuneClouds
                       - SaturnClouds
                       - VenusClouds

恭喜，你已经装好 RSSVE 了！启动 KSP，享受新的视觉效果吧！别忘了在追踪站里通过 E.V.E 按钮打开 EVE Config Editor，把它们「Apply」应用上。

### 参考版本列表

| KSP 版本 | RSSVE 版本 | Kopernicus 版本 | Module Manager 版本 | EVE 版本 | Scatterer 版本 |
|:-----------:|:-------------:|:------------------:|:----------------------:|:-----------:|:-----------------:|
|   _1.7.3_   |   1.6.1-RC1   |      1.7.3-1       |         4.0.3          |   1.7.3-0   |       0.0540      |
|   _1.6.1_   |   1.6.1-RC1   |      1.6.1-10      |         4.0.3          |   1.4.2-2   |       0.0540      |
|   _1.5.1_   |   1.4.5-RC1   |      1.5.1-11      |         4.0.3          |   1.4.2-2   |       0.053       |
|   _1.4.5_   |   1.4.5-RC1   |      1.4.5-16      |         4.0.3          |   1.4.2-2   |       0.053       |
|   _1.3.1_   |   1.3.1-6     |      1.3.1-25      |         3.0.4          |   1.2.2-1   |       0.0320b     |
|   _1.2.2_   |   1.2.2-RC4   |      1.2.2-11      |         2.7.6          |   1.2.2-1   |       0.0320      |
|   _1.1.3_   |   N/A         |      N/A           |         N/A            |   N/A       |       N/A         |
