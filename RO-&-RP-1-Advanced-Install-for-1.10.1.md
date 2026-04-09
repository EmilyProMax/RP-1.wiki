> [!WARNING]
> This installation guide is outdated and not meant for the current version of KSP. Please refer to https://github.com/KSP-RO/RP-1/wiki/Installation instead.

Welcome to the Advanced Installation instructions for RSS, RO, and RP-1 on KSP 1.10.1. 

RSS/RO/RP-1 is complex and fragile. __Please carefully read and follow every word of this detailed guide.__ If you want an express guide, go [here](https://github.com/KSP-RO/RP-0/wiki/RO-&-RP-1-Installation-for-1.10.1).

Not following this guide to the letter will break things and make you very frustrated. Following this guide is also a requirement to ask for support.

### Table of Contents

**Disclaimer: [Known Issues](#disclaimer-known-issues)**

**1. Main Installation Instructions**

* [Preparing a New Install](#preparing-for-Installation)
* [Main Installation](#main-installation)

**2. [Optional Visual & Sound Mods](#optional-visual--sound-mods)**

**3. [Next Steps](#3-next-steps)**

**4. Optional Instructions**
* [Hide Unconfigured Parts](#hide-unconfigured-parts)
* [Get the Latest Realism Overhaul](#get-the-latest-realism-overhaul)

## Disclaimer: Known Issues
_Note: These are the issues you will encounter if you follow this guide exactly. They are mostly harmless._

* EVE doesn't load clouds over Earth as displayed in the main menu.  This is normal and expected.
* If your game freezes right before loading the main menu, give it time. If it persists more than a few minutes just close it and launch again.
* Using SCANsat v20+ will cause extreme memory usage, often in excess of 32 GB. This can be resolved by going to SCANSat/PluginData/Settings.cfg, and setting "VisibleMapsActive = False"
* If you have a Linux installation, you have to start the game from the local game directory, or the game will pick up the wrong physics files (resulting in procedural wings overheating at launchpad and other issues)
* The Toroidal and Radial tanks from ROTanks have some [texture issues](https://github.com/KSP-RO/ROTanks/issues/43).
* The Persistent Thrust mod can cause some engines to not produce any thrust. Avoid it.
* KER can cause random crashes in the flight scene. This is usually accompanied by `RCS exceeded loop count` logspam.

## §1: Main Installation Instructions

_Note: This is a guide for **KSP 1.10.1**. If you wish to install on a different version, you will need a different guide._

### Preparing for Installation

1. Install a new copy of KSP 1.10.1. Do not try to install on top of your old modded KSP. 
    * **NOTE**: If this is a Steam controlled copy rename or move the game directory (in `Steam/steamapps/common/`) so that Steam cannot find your modded installation and attempt to overwrite or change it.
    * If you are not already on KSP 1.10.1, you can downgrade your KSP install in Steam: go to Properties for KSP in the Steam Library, go to the Betas tab, and choose 1.10.1 in the dropdown.
2. Install [CKAN](https://github.com/KSP-CKAN/CKAN/releases) and point it at your new KSP 1.10.1 installation.
    * If you don't know how to install or use CKAN, read [CKAN 101](CKAN-101).
    * **NOTE**: CKAN will not overwrite a mod folder that you installed/modified manually. Unless you already know what you're doing, make sure that your `GameData` folder ONLY contains the `Squad` folder. 
    * Go into Settings in the top left corner and click "Compatible KSP versions". Make sure to add a checkmark for 1.8 and 1.9 versions but **no** other versions.
    * Add the Mechjeb-dev Repository:
    1. Open CKAN and go to Settings → CKAN Settings. 
    2. Locate the list of Metadata Repositories and press New.
    3. Select the one called `MechJeb2-dev` and confirm it is added to the list. 

### Main Installation
_Note: Pay attention when choosing to install a suggested mod.  Have an idea of what it does and if you want those features. Most mods will have a forum page that includes a brief description of their functionality._

3. Via CKAN, select **Realism Overhaul** if you want to play sandbox only, or **Realistic Progression One** if you want to play career or sandbox.
4. Press green "Apply changes" button to start installing the selected mods and dependencies. 
Do **NOT** let CKAN install any "Suggestions", but the "Recommendations" are indeed recommended and should be installed unless you know what you are doing. Do note that some of the recommended mods have to be chosen from 2 options:

    * `MechJeb 2 2.11.0.0` will be selected by default. Uncheck it and instead select `MechJeb 2 - DEV RELEASE` right below it for the latest MJ updates.
 
    * When installing RealAntennas, you will be prompted to choose a version of KSPBurst - either the full version (just KSPBurst) or KSPBurst lite. **Choose the full version**, as that greatly improves performance.

    * Ven's Stock Revamp __or__ ReStock: Both mods change the models of stock parts. This is pretty much a matter of preference. Just do not install both, and make sure you do not remove Ven's Core and Ven's New Parts.

    * TestFlight __or__ TestLite: Both implement engine failures and rated burn times, in slightly different ways. TestFlight has had more recent updates and is required for certain new RO features, but TestLite is still a fine choice too.

    * RCS Build Aid __or__ RCS Build Aid Continued: either should be fine, flip a coin. The original was recently revived, and may or may not now be more advanced than its spinoff

5. Via CKAN, Select **one** of the "Real Solar System Textures" in the resolution you want to play with.  Higher resolutions look better but at the cost of performance and higher RAM/GPU requirements.

6. Launch KSP to verify that the game runs.  Go into a new Sandbox or Career mode and just check that nothing looks obviously wrong or explodes.

7. _Optional_: Install Principia. See the link at the top of this README to download: https://github.com/mockingbirdnest/Principia/blob/master/README.md
    * **WARNING:** Principia is a complete modification of KSP, changing fundamentally how the game works. It may induce some bugs, and even when it works perfectly it makes learning the RP-1 mechanics even more difficult. Think twice or thrice before installing it if you never played both RP-1 and Principia.
    * _What is Principia and why should I care?_ If you're a hardcore orbital mechanics enthusiast and have lamented that KSP doesn't properly simulate orbital perturbations and Lagrange points, then Principia is for you.  If you're either new to RP-1 or are scratching your head and asking "What's a Lagrange point?" then you should probably pass on Principia and focus on mastering all the other the game mechanics. Only few orbits around the moon are stable, building comms network around moons is possible only for couple of months.  Read [this overview (also linked in the sidebar)](https://github.com/mockingbirdnest/Principia/wiki/Concepts) for more info. 
    * __NOTE__: Principia and Persistent Rotation conflict, as Principia provides & implements a more realistic model for rotation during timewarp.

### Optional Visual & Sound Mods

* RSSVE greatly improves the visuals in the solar system. It's highly recommended. Choose the low or high resolution version depending on your RAM and CPU/GPU power.
* RSS-CanaveralHD gives you a high-resolution Cape Canaveral / Kennedy Space Center terrain. You can also install CanaveralPads for additional launch sites along the Cape. **These will do nothing for you if you want to fly from a different launch site than the Cape, so it is very optional.**
* Distant Object Enhancement improves visuals of distant planets and vessels in flight.
* PlanetShine adds reflected light from planetary albedo.
* TUFX adds post-processing to KSP visuals.
    * See also: [TUFX settings tweak](https://github.com/KSP-RO/RP-0/wiki/New-FAQs#i-cant-see-any-continents-in-map-view-or-the-continents-are-really-hard-to-see)
* RSS Correct Ultra High Resolution Unique Galaxy Background CubeMap for the best and most realistic skybox for RSS from here [Skybox KSP forum link](https://forum.kerbalspaceprogram.com/index.php?/topic/166476-rss-correct-ultra-high-resolution-unique-galaxy-background-cubemap/)
Load with your preferred way of texture replacing (tested with CKAN TextureReplacer install on 1.8 - 1.10)
* AudioMuffler v2.6.1, from release: https://github.com/SerTheGreat/Audio-Muffler-Redux/releases

## §3: Next Steps
Congrats, you're done. Here's what you should do next: 

1. Consider trying some of the optional installation steps below.
2. Maybe install even more mods from our [Recommended Extra Mod List](Recommended-Extra-Mods). Note that page is a mix of KSP versions and some of the information there might not be as up to date as this page.  Consider **this** page to be correct if the two contradict each other.
3. Proceed to [New Career Setup](New-Career-Settings) if you are playing RP-1.
4. Consider some [thoughtful musings](Proper-Care-and-Feeding-of-Your-Install) about your new installation.
5. Finally, scroll back up and locate the wiki sidebar. The "**Getting Started**" section contains a wealth of information for help and instruction. 
6. If it's your first time playing RP-1, read the [tutorial](https://github.com/KSP-RO/RP-0/wiki/First-Rocket-&-Early-Career-Tutorial) and the [FAQ](https://github.com/KSP-RO/RP-0/wiki/New-FAQs).

## §4: Optional Instructions

### Hide Unconfigured Parts
If you want to clean up your parts list in the VAB, make empty folders called `NoNonRO` and `NoNonRP0` in your `GameData` folder to hide parts not properly setup for RO and RP1. If you've already launched KSP (as you should have, to verify installation), delete ModuleManager.ConfigCache in GameData to force ModuleManager to regenerate its configs.