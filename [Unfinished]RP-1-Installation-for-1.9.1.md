# **WARNING! UNFINISHED**

Welcome to the installation instructions for RSS, RO, and RP-1 on KSP 1.9.1.

RSS/RO/RP-1 is complex and fragile. Please carefully read and follow every word of this detailed guide.

Not following this guide to the letter will break things and make you very frustrated. Unlike previous guides, this is a complete guide to install not only core RO/RP-1 but also the essential extra mods used alongside it. As a result, it is LONG. Don't be intimidated by the length; the extra words are to better hold your hand through the process.

### **Table of Contents**

Method 1: via CKAN (automatic installation)

1. Main Installation Instructions

[Method 2: via GitHub (manual installation)](https://github.com/KSP-RO/RP-0/wiki/RP-1-Installation-for-1.9.1#Method-2-via-github-manual-installation)

1. [Preparing for installing](https://github.com/KSP-RO/RP-0/wiki/RP-1-Installation-for-1.9.1#1-preparing-for-installing)

## **Method 2: via GitHub (manual installation)**

### **§1. Preparing for installing**

1. Install a new copy of KSP 1.9.1. Do not try to install on top of your old modded KSP.

* NOTE: If this is a Steam controlled copy, rename or move the game directory (in `Steam/steamapps/common/`) so that Steam cannot find your modded installation and attempt to overwrite or change it.

2. Delete all _files_ out of the `Ships` folder and subdirectories (including those inside `@thumbs`), but leave the _folders_.

### **§2. Install _Real Solar System_**

3. Download the following hard dependancies and install them accordingly:

* [Kopernicus Planetary Modifier](https://github.com/Kopernicus/Kopernicus/releases)

* Module Manager (included in _Kopernicus_)

* [KSCSwitcher](https://github.com/KSP-RO/KSCSwitcher/releases) - adds many many more launch sites to choose from via the tracking station view

* [RSSDateTimeFormatter](https://github.com/KSP-RO/RSSTimeFormatter/releases) - corrects the display of Real Solar System's time scheme starting in 1950 and makes the default calendar show the correct year, month and day.

4.Download and install the latest RealSolarSystem itself:

* [https://github.com/KSP-RO/RealSolarSystem/releases](https://github.com/KSP-RO/RealSolarSystem/releases)

5.Download and install the texture pack for RealSolarSystem from the texture repository. Available packages include 2k, 4k or 8k resolution - you only need one!

* [https://github.com/KSP-RO/RSS-Textures/releases](https://github.com/KSP-RO/RSS-Textures/releases)

### **§3. Install _Realism Overhual_**

6.Install these dependencies of _Realism Overhual_:

* [Advanced Jet Engine](https://github.com/KSP-RO/AJE/releases/tag/v2.15.0) v2.15.0

* [Ferram Aerospace Research Continued](https://github.com/dkavolis/Ferram-Aerospace-Research/releases/latest) v0.15.11.3 ~ v0.16.0.1 (here is _latest_)

* Module Manager (included in _Kopernicus_)

* Modular Flight Integrator (included in _Kopernicus_)

* [Solver Engines Plugin](https://github.com/KSP-RO/SolverEngines/releases/tag/v3.8.0) v3.7.5~v3.8.0 (here is v3.8.0)

* [Kerbal Joint Reinforcement - Continued](https://github.com/KSP-RO/Kerbal-Joint-Reinforcement-Continued/releases/tag/v3.5.0) v3.4.0~v3.5.0 (here is _latest_)

* [Real Chute](https://github.com/StupidChris/RealChute/releases/tag/v1.4.8) v1.4.7.6~v1.4.8 (here is v1.4.8)

* [Real Fuels](https://github.com/NathanKell/ModularFuelSystem/releases/latest) v12.8.5 (here is _latest_)

  * NOTE: _Real Fuels_ v12.8.5 will warn that it is incompatible with KSP 1.9.1, but we can use it normally in KSP 1.9.1.

* [Community Resource Pack](https://github.com/BobPalmer/CommunityResourcePack/releases) v1.4.1.0~v1.4.2 (here is _all_)

  * NOTE: According to CKAN and `CRP.version` (in `GameData\CommunityResourcePack`), _Community Resource Pack_ v1.4.2 is compatible with KSP 1.9.1, but its GitHub page doesn't say that there is a version that is compatible with KSP 1.9.1, v1.3.0.0 is compatible with KSP 1.8, v1.4.1.0 is compatible with KSP 1.10, v1.4.2 is for KSP 1.11. You should choose what version you would install. Besides, v1.4.1.0~v1.4.2 all can work normally under KSP 1.9.1.

* [Real Heat](https://github.com/KSP-RO/RealHeat/releases/latest) v5.1 (here is _latest_)

* [Real Plume](https://github.com/KSP-RO/RealPlume/releases/latest) v13.2.0~v13.3.2 (here is _latest_)

* SmokeScreen

  * [SmokeScreen v2.8.14.0](https://ksp.sarbian.com/jenkins/job/SmokeScreen/87/artifact/SmokeScreen-2.8.14.0.zip)

  * [SmokeScreen-RO v2.8.12.0](https://ksp.sarbian.com/jenkins/job/SmokeScreen-RO/6/artifact/SmokeScreen-RO-2.8.12.0.zip)

  * NOTE: v2.8.12.0 is specifically for _Realism Overhaul_, but it's for KSP 1.7.3; v2.8.14.0 is for KSP 1.9.1, but not specifically for _Realism Overhaul_.

7. Download these dependencies of _Realism Overhual_, but don't install them now:

8. Follow these steps to install _dependencies_ in Step 7:

  1, Copy `FAR_0_16_0_1_Mader.zip\Ships` into _KSP root directory_.

  2, Just copy `FAR_0_16_0_1_Mader.zip\GameData\FerramAerospaceResearch` into `GameData`  folder, don't copy any other document.

  3, Just copy `RealFuels_v12.8.5.zip\GameData\RealFuels` into `GameData` folder, don't copy any other document.

9. Download [Realism Overhual](https://github.com/KSP-RO/RealismOverhaul/releases/latest), and copy _all folders_ in `RealismOverhaul-v12.8.1.zip` into _KSP root directory_.

### **§4 Install _Realistic Progression One_**

**The steps from here are not necessarily done step by step. The next steps are based on the installation steps of RP-1 1.8.1, the Mod list of RP-0, the column of two Up Zhu (identity similar to Youtuber) on Bilibili, and my own experience.**

10. Then, install these Mods:

  * [Community Tech Tree](https://github.com/post-kerbin-mining-corporation/CommunityTechTree/latest) v1.3.4.1~1.3.4.3 (here is _latest_)

  * [Retractable Lifting Surface](https://github.com/linuxgurugamer/RetractableLiftingSurface/releases/latest) v0.2.0~0.2.1.1 (here is _latest_)

  * [Ven's Stock Part Revamp](https://github.com/Kerbas-ad-astra/Stock-Revamp/releases/latest) v1.15.1 (here is _latest_)

  * [Contract Configurator](https://github.com/jrossignol/ContractConfigurator/releases/latest) v1.29.0~1.30.5 (here is _latest_)

  * [Custom Barn Kit](https://ksp.sarbian.com/jenkins/job/CustomBarnKit/43/artifact/CustomBarnKit-1.1.20.0.zip)

11. Download these _Mods_, but don’t install them now:

  * [SXTContinued](https://github.com/linuxgurugamer/SXTContinued/releases/latest) v0.3.29.3~0.3.29.5 (here is _latest_)

  * [Firespitter Core & FiresPitter Resource Config](https://github.com/snjo/Firespitter/releases/latest) v7.17 (here is _latest_)

    Note: _Firespitter Core_ & _FiresPitter Resource Config_ are 2 parts of _Firespitter_ Mod, so you just need to download one document (that is `Firespitter_7.17.zip`).

12. Follow these steps to install _Mods_ in step 11:

    1,Just copy `SXTContinued-1.8.0-0.3.29.5.zip\GameData\SXT` folder into `GameData` folder, don’t copy any other document.

    2,Just copy `Firespitter_7.17.zip\Firespitter\Plugins\Firespitter.dll` into `GameData\Firespitter\Plugins` folder, don’t copy any other document.

    3,Just copy `Firespitter_7.17.zip\Firespitter\Resources` folder into `GameData\Firespitter` folder, don’t copy any other folder

  * [Deadly Reentry Continued](https://github.com/Starwaster/DeadlyReentry/releases/latest) v7.8.0 (here is _latest_)