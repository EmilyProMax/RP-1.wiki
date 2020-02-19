Ignore this; go to https://github.com/KSP-RO/RSSVE/wiki/Installation-Guide

TODO: someday delete this page. not doing it now, there might still be links to it somewhere

**NOTE**: Do you know how to install mods from github? If not, you're going to have a bad time. [Read this first](https://github.com/KSP-RO/RP-0/wiki/How-To-Install-a-Mod-From-Github). CKAN installations are not supported by RSSVE. All required mods _must_ be installed and managed manually.

## Install Dependencies

Assuming that you already have installed Real Solar System; download and install the following required mods _according to the mod version table_ at the bottom of this article:
* [Module Manager](https://ksp.sarbian.com/jenkins/job/ModuleManager), version 4.0.3 for 1.6.1 players, consult the table below otherwise. 
  * _Note: You just want the .dll, not the whole folder._
* [Environmental Visual Enhancements](https://github.com/WazWaz/EnvironmentalVisualEnhancements/releases), version 1.4.2-2 for 1.6.1 players, consult the table below otherwise.
   * _Note: only EnvironmentalVisualEnhancements-X.Y.Z.W.zip is required._
* [Scatterer](http://spacedock.info/mod/141/scatterer), version 0.0540 for 1.6.1, you get the idea.

_Note: it is possible to install and use RSSVE even if a compatible KSP version is not listed, as long as the minimum required dependencies (Kopernicus, Module Manager, EVE and RSS) are installed and working correctly._

### Install Optional Mods:
Optional (but recommended) mods for RSSVE include:

_Note: this list may be outdated for 1.6.1. In that case, better to refer to [our official suggestions](https://github.com/KSP-RO/RP-0/wiki/Recommended-Extra-Mods/#5-pretty-graphics--sound-mods)._

* [Community Terrain Textures Pack](https://github.com/Galileo88/Community-Terrain-Texture-Pack/releases)
* [Distant Object Enhancement](https://github.com/MOARdV/DistantObject/releases)
* [Flare Replacer](https://github.com/Galileo88/FlareReplacer/releases)
* [PlanetShine](https://kerbal.curseforge.com/projects/planetshine)
* [Texture Replacer](https://github.com/ducakar/TextureReplacer/releases) (for use in conjunction with [Galenmacil's RSS Galaxy Skybox](https://forum.kerbalspaceprogram.com/index.php?showtopic=166476))
* [VaNnadin's 16K RSS Texture Pack](https://spacedock.info/mod/1357/VaNnadin%27s%2016K%20RSS%20texture%20pack)

## Install RSSVE

Download [Real Solar System Visual Enhancements](🚧 FIXME: dead link! 🚧)(https://github.com/PhineasFreak/RSSVE/tags), version 1.6.1-RC1 if you are on 1.6.1, check the table below otherwise. 

[RSSVE has been orphaned; this fork should do for now](https://github.com/jrodrigv/RSSVE/releases)

## Confirm Installation

As you know from reading [the how-to guide](https://github.com/KSP-RO/RP-0/wiki/How-To-Install-a-Mod-From-Github), you'll need to decompress the zip file, find the "RSSVE" folder, and then copy it to inside your KSP's GameData folder.

_Note: don't put the "RSSVE-X.Y.Z-RC1" folder in your GameData directory. You want the "RSSVE" folder instead. Might need to poke around a bit to find it._

Make sure your final installation tree looks like this, plus whatever other mods you've got installed:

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

_Note: if you are upgrading then it is necessary to completely remove any previous versions of RSSVE that you have installed._

## Select textures
In your new /GameData/RSSVE/Textures/MainTextures folder, there should be a number of folders, most of which end in _LR or _HR. It should look like this:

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

You'll need to rename all the folders so that they don't have _LR or _HR on the end. Depending on your computer hardware you have the option to keep either the low resolution (LR, 4K & 8K textures) or the high resolution (H, 16K & 32K textures) cloud packs. Delete whichever ones you don't want. 

_Note: the high resolution cloud pack requires at least 16 GB of system RAM and 4 GB of VRAM and it is currently only applicable for the Earth and Jupiter._

When you're done, it should look like this: 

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

Congratulations, you have installed RSSVE! Launch KSP and enjoy the new visual effects! Don't forget to "Apply" them in the EVE Config Editor via the E.V.E button in the Tracking Station.

### Reference Version List

| KSP Version | RSSVE Version | Kopernicus Version | Module Manager Version | EVE Version | Scatterer Version |
|:-----------:|:-------------:|:------------------:|:----------------------:|:-----------:|:-----------------:|
|   _1.7.3_   |   1.6.1-RC1   |      1.7.3-1       |         4.0.3          |   1.7.3-0   |       0.0540      |
|   _1.6.1_   |   1.6.1-RC1   |      1.6.1-10      |         4.0.3          |   1.4.2-2   |       0.0540      |
|   _1.5.1_   |   1.4.5-RC1   |      1.5.1-11      |         4.0.3          |   1.4.2-2   |       0.053       |
|   _1.4.5_   |   1.4.5-RC1   |      1.4.5-16      |         4.0.3          |   1.4.2-2   |       0.053       |
|   _1.3.1_   |   1.3.1-6     |      1.3.1-25      |         3.0.4          |   1.2.2-1   |       0.0320b     |
|   _1.2.2_   |   1.2.2-RC4   |      1.2.2-11      |         2.7.6          |   1.2.2-1   |       0.0320      |
|   _1.1.3_   |   N/A         |      N/A           |         N/A            |   N/A       |       N/A         |