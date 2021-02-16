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

**The steps from here are not necessarily done step by step. The next steps are based on the installation steps of RP-1 1.8.1, the Mod list of RP-0, the column of two Up Zhu (identity similar to Youtuber) on Bilibili, and my own experience. I will write a brief introduction to these Mods.**

10. Then, install these Mods (Mods in step 10~13 are _Dependencies_ of _Realistic Progression Zero_):

  * [Community Tech Tree](https://github.com/post-kerbin-mining-corporation/CommunityTechTree/latest) v1.3.4.1~1.3.4.3 (here is _latest_)

  The _Community Tech Tree_ is a mod designed to extend the stock technology tree to accommodate many community mods in an inclusive and extensible manner. It provides new and extended branches for command pods, thermal management, ion engines, nuclear power and propulsion, and many more useful nodes.

  * [Retractable Lifting Surface](https://github.com/linuxgurugamer/RetractableLiftingSurface/releases/latest) v0.2.0~0.2.1.1 (here is _latest_)

  This is a small module which allows you to have a folding wing or other retractable lifting surface.  It allows for an integrated control surface (only one at this time).

  * [Ven's Stock Part Revamp](https://github.com/Kerbas-ad-astra/Stock-Revamp/releases/latest) v1.15.1 (here is _latest_)

  This part pack replaces several of the stock textures and models, hopefully making them more beautiful in the process.

  * [Contract Configurator](https://github.com/jrossignol/ContractConfigurator/releases/latest) v1.29.0~1.30.5 (here is _latest_)

  A config-file based solution for creating new contracts!

  * [Custom Barn Kit](https://ksp.sarbian.com/jenkins/job/CustomBarnKit/43/artifact/CustomBarnKit-1.1.20.0.zip)

  A small plugin to change a bunch of parameters related to career, science, the buildings upgrade cost and when various features are unlocked.

11. Download these _Mods_, but don’t install them now:

  * [SXTContinued](https://github.com/linuxgurugamer/SXTContinued/releases/latest) v0.3.29.3~0.3.29.5 (here is _latest_)

  SXT -Stock eXTension: "I'm aiming to make a memory light 'Stock-a-like' expansion pack that relies solely using the MODEL{} to reference Squad's textures and get a lot of 'bang for buck'. Which means that the RAM usage is as low as you can get."(from _Forum_)

  * [Firespitter Core & FiresPitter Resource Config](https://github.com/snjo/Firespitter/releases/latest) v7.17 (here is _latest_)

  Propeller plane and helicopter parts for Kerbal Space Program. Feature rich plugin used in numerous mods.

    Note: _Firespitter Core_ & _FiresPitter Resource Config_ are 2 parts of _Firespitter_ Mod, so you just need to download one document (that is `Firespitter_7.17.zip`).

12. Follow these steps to install _Mods_ in step 11:

    1,Just copy `SXTContinued-1.8.0-0.3.29.5.zip\GameData\SXT` folder into `GameData` folder, don’t copy any other document.

    2,Just copy `Firespitter_7.17.zip\Firespitter\Plugins\Firespitter.dll` into `GameData\Firespitter\Plugins` folder, don’t copy any other document.

    3,Just copy `Firespitter_7.17.zip\Firespitter\Resources` folder into `GameData\Firespitter` folder, don’t copy any other folder.

13. Nest, install these Mods (These are _Recommendations_ of _Realism Overhaul_, and are _Requirements_ of _Realistic Progression Zero_):

  * [B9 Procedural Wings](https://github.com/Rafterman82/B9-PWings-Fork/releases/latest) v1.00(v1.0.0) (here is _latest_)

  Find the parts in the Aero section in the editor; Press "j" to bring up the part settings; On the sliders left clicking the buttons on either side will do a large increment change, right click for a small increment change and fine tuning; An alternate texture is provided. You can also overwrite the texture if you wish; A test aircraft is supplied with control surfaces setup including spoilers, levcons, canards, flaps etc. This aircraft functions in stock aero and with FAR use it as a guide or to test if the mod is functioning.

  * [Deadly Reentry Continued](https://github.com/Starwaster/DeadlyReentry/releases/latest) v7.8.0 (here is _latest_)

  _Deadly Reentry_ balances part thermal properties; If parts get too hot then they may catch fire. (or begin to melt; depends on if they are logically flammable or not); Parts and Kerbals that experience excessive G forces for excessive periods of time may fail/die.

  * [Hangar Extender](https://github.com/linuxgurugamer/FShangarExtender/releases/latest) v3.6.0 (here is _latest_)

  This plugin extends the usable area when building in the SPH or VAB, so you can build outside or above the building. Useful for building large aircraft carriers or tall rockets.

  * [MechJeb 2](https://ksp.sarbian.com/jenkins/job/MechJeb2-Release/25/artifact/MechJeb2-2.9.2.0.zip) v2.9.2 (here is v2.9.2)

  _Anatid Robotics_ and _Multiversal Mechatronics_ proudly presents the first flight assistant autopilot: MechJeb

  The famous _MJ_, don’t need me to say anything.

  * [Procedural Fairings](https://github.com/KSP-RO/ProceduralFairings/releases/latest) v1.8.1~1.8.3 (here is _latest_)

  Procedural Fairings is a mod that creates fairings that can automatically reshape for any attached payload.

  * [Procedural Fairings - For Everything](https://github.com/KSP-RO/ProceduralFairings-ForEverything/releases/latest) v0.3.0 (no version for 1.9.1) (here is _latest_)

  Procedural Fairings For Everything (PFFE) replaces / adds to fairings and fairing bases in mods to use Procedural Fairings instead of the stock fairings, or the various other means that mods have come up with to add fairings to their packs. The more recent versions support the stock part variants as well as coloring from Textures Unlimited.

  * [Procedural Parts](https://github.com/KSP-RO/ProceduralParts/releases/latest) v2.0~2.1.2 (here is _latest_)

  Procedural Parts allows you to procedurally generate a number of different parts in a range of sizes and shapes. The parts are fully tweakable with multiple options for customization of the shape, surface texture, and other parameters.

  * _RemoteTech_ or _RealAntennas_

    Note: RemoteTech is not a dependency of RP-1 (although it's in _Recommendations_ of _Realism Overhaul_). you can use RealAntennas instead of RemoteTech.

    [RemoteTech](https://github.com/RemoteTechnologiesGroup/RemoteTech/releases/tag/1.9.6) v1.9.6

  RemoteTech is a modification for Squad’s ‘Kerbal Space Program’ (KSP) which overhauls the unmanned space program. It does this by requiring unmanned vessels have a connection to Kerbal Space Center (KSC) to be able to be controlled. This adds a new layer of difficulty that compensates for the lack of live crew members.It also adds Signal Delay.

    [RealAntennas](https://github.com/DRVeyl/RealAntennas/releases/latest) v1.1~1.3.0 (here is _latest_)

  The primary driver for this mod is to replace the KSP notion of an individual antenna having a "range" as a singular value that presumably derives from its gain and its transmission power. KSP's stock CommNet doesn't expose enough to change this behavior without replacing a few layers of classes.

  * [TestFlight Core](https://github.com/KSP-RO/TestFlight/releases/latest) v12.0.0 (here is _latest_)

  TestFlight is an add-on for Kerbal Space Program that simulates the effect of increasing the reliability of your space hardware through flight testing.

    Note: You ONLY NEED to download TestFlight Core! NOT Stock Config! RP-1 has its own config.

  * [Textures Unlimited](https://github.com/shadowmage45/TexturesUnlimited/releases) v1.5.10.25 (here is _latest_)

  The Textures Unlimited addon brings the Unity 5 Standard shader functions to KSP along with a suite of utilities for loading shader and model asset bundles, and a host of shader and texture-related functions to support them.  It does not add any new part or textures by itself, but is intended to be used and distributed by other mods who do not wish to develop their own plugin code or shaders.

  * [Principia](https://forum.kerbalspaceprogram.com/index.php?/topic/162200-*) latest version (this link is the link of its forum thread)

  This mod aims to replace KSP's unstable physics integration with a higher-order symplectic integrator, adding n-body Newtonian gravitation in the process.

    Note: This Mod is also not a dependency of RP-1. If your computer is OK, and you want to try multi-body gravity in the real world (or you pursue more real), you should install this Mod. This mod will update every Lunar Month.