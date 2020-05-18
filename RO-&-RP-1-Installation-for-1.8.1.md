Welcome to the installation instructions for RSS, RO, and RP-1 on KSP 1.8.1. 

RSS/RO/RP-1 is complex and fragile. __Please carefully read and follow every word of this detailed guide.__ 

Not following this guide to the letter will break things and make you very frustrated. Unlike previous guides, this is a complete guide to install not only core RO/RP-1 but also the essential extra mods used alongside it. As a result, it is _LONG_. Don't be intimidated by the length; the extra words are to better hold your hand through the process.

### Table of Contents

**Disclaimer: [Known Issues](#0-known-issues)**

**1. Main Installation Instructions**

* [Preparing a New Install](#preparing-for-Installation)
* [Main Installation](#main-installation)
* [Updating Broken Mods](#updating-broken-mods)

**2. Additional Mod Installation**
* [Essential Extra Mods](#essential-extra-mods)
* [Visual & Sound Mods](#visual--sound-mods)

**3. [Next Steps](#3-next-steps)**

**4. Optional Instructions**
* [Hide Unconfigured Parts](#hide-unconfigured-parts)
* [Get the Latest Realism Overhaul](#get-the-latest-realism-overhaul)

## Disclaimer: Known Issues
_Note: The following is an incomplete list Neph is putting together as he remembers things. These are the issues you will encounter if you follow this guide exactly. They are mostly harmless._

* Proc tanks appear black in the editor sidebar.
* ROTanks are missing their top in the editor sidebar.
* Even if you installed the right version of RSSVE, AVC will tell you that it's incompatible with your KSP and Unity version.
* Scatterer doesn't load clouds over Earth as displayed in the main menu (not new in 1.8).
* NoNonProc doesn't do anything yet.
* __FIXED__?: The "perfectly rigid clamps" option of KJR tends to break vehicles on the pad.

## §1: Main Installation Instructions

_Note: This is a guide for KSP 1.8.1. If you wish to install on a different version, you will need a different guide._

### Preparing for Installation

1. Install a new copy of KSP 1.8.1. Do not try to install on top of your old modded KSP. 
    * **NOTE**: If this is a Steam controlled copy rename or move the game directory (in `Steam/steamapps/common/`) so that Steam cannot find your modded installation and attempt to overwrite or change it.
2. Delete all _files_ out of the `Ships` folder and subdirectories (including those inside `@thumbs`), but leave the _folders_. This is because CKAN is dumb, and we need to fix its stupid hangups about things that don't matter. 
3. Install CKAN and point it at your new KSP 1.8.1 installation.
    * If you don't know how to install or use CKAN, read [CKAN 101](CKAN-101).
    * **NOTE**: CKAN will not overwrite a mod folder that you installed/modified manually. Unless you already know what you're doing, make sure that your `GameData` folder ONLY contains the `Squad` folder. 

### Main Installation
_Note: Do **NOT** allow CKAN to install recommendations/suggestions. **NEVER** allow CKAN to install recommendations/suggestions._

4. Via CKAN, select Real Solar System and its dependencies.
   * Select the texture set you want (2k, 4k, 8k or 16k).
5. Via CKAN, select Realism Overhaul and its dependencies. 

_Note: If you do **NOT** wish to play RP-1, the career mod for RSS+RO, **STOP NOW**. Install the mods you have selected in CKAN. You are done. You may now [jump to the next section](#2-additional-mod-installation), where you have the option to install essential extra mods. Otherwise, continue reading._

6. Via CKAN, select Realistic Progression One v1.4.1 and its dependencies. 
7. Press install to install all the mods in your change set now. Do **NOT** let CKAN install any "Recommendations" or "Suggestions". Deselect all those before you continue.

### Updating Broken Mods
_Note: These steps are only required because some of RP-1's dependencies are still in development for v1.8.1._

8. Go into `GameData\DeadlyReentry\Plugins` and replace the .dll with this one: https://www.dropbox.com/s/swzx88yinwf4hqv/DeadlyReentry.dll?dl=1
	* This is required for now because otherwise current DRE will randomly crash your game before the main menu.
9. Go into your GameData folder and COMPLETELY DELETE the `FerramAerospaceResearch` folder.
10. Install FAR from Github dev branch: https://github.com/dkavolis/Ferram-Aerospace-Research/tree/dev
	* This is required for now because current FAR release has a drag bug that makes maintaining proper ullage in some sounding rockets impossible.
11. Launch KSP and make sure everything works.

## §2: Additional Mod Installation
Just RO/RP-1 is never enough. You probably want some more mods. This section contains detailed installation instructions for the most essential ones.

Some of these mods may only be for an older version of KSP but will still work.  To make sure you see them in CKAN, Tell CKAN to allow Compatible KSP Versions of 1.8, 1.7, 1.6.

### Essential Extra Mods
1. Open CKAN and go to Settings → CKAN Settings. 
2. Locate the list of Metadata Repositories and press New.
3. Select the one called `MechJeb2-dev` and confirm it is added to the list. 
4. Close settings and press the refresh button.
5. Select the following mods:
    * B9 Aerospace Procedural Wings (Fork)
    * KRASH
    * KSP Wheel
    * Kerbal Engineer Redux
    * Kerbalism - Realism Overhaul Configs
    * Mechjeb 2 - DEV RELEASE
    * Persistent Rotation (do not install if you intend on using Principia)
    * Procedural Fairings
    * Procedural Parts
    * RealAntennas
    * ROEngines
    * ROCapsules
    * ROTanks
    * ROSolar
    * RSS DateTime Formatter
    * Hangar Extender
    * Ven's Stock Revamp
    * _Optional:_ Semi-Saturable Reaction Wheels
    * _Optional:_ Atmospheric Autopilot
    * _Optional:_ Editor Extensions Redux
    * _Optional:_ Filter Extensions
    * _Optional:_ Kerbal Alarm Clock 
    * _Optional:_ Kerbal Renamer
    * _Optional:_ Procedural Fairings for Everything (requires Procedural Fairings - download the [1.7 release from GitHub](https://github.com/KSP-RO/ProceduralFairings-ForEverything/releases))

6. Install the selected mods. Ignore the suggestions & recommendations for now.
7. Read [this biased comparison](TestLiteVsTestFlight) and decide if you'd rather play with TestFlight or TestLite. Do NOT install both.
    * TestFlight can be installed via CKAN.
    * TestLite can be installed from this link: https://1drv.ms/u/s!ApWZXOEZJxA5gpRWza9Pm3ulkeKq7g
8. _Optional_: Install Principia. See the link at the top of this README to download: https://github.com/mockingbirdnest/Principia/blob/master/README.md
    * _What is Principia and why should I care?_ It's a brilliant, incredible mod that makes gravitation and rotation MUCH more realistic. In this author's opinion, Principia is the single greatest mod ever written for KSP. Read [this overview (also linked in the sidebar)](https://github.com/mockingbirdnest/Principia/wiki/Concepts) for more info. 
    * __NOTE__: Principia and Persistent Rotation conflict, as Principia provides & implements a more realistic model for rotation during timewarp.

### Visual & Sound Mods
9. Download and install:
    * AudioMuffler v2.6.1, from release: https://github.com/SerTheGreat/Audio-Muffler-Redux/releases
    * Distanct Object Enhancement v2.0.0.2, from release: https://github.com/TheDarkBadger/DistantObject/releases
    * EVE v1.8.0-2, from release: https://github.com/WazWaz/EnvironmentalVisualEnhancements/releases (Note EVE's instructions make mention of configs, just ignore those instructions and follow these)
    * PlanetShine v0.2.6.3, from release: https://github.com/prestja/ksp-planetshine/releases/
    * RSSVE v1.7.3-RC1, from release: https://github.com/KSP-RO/RSSVE/releases/
      * You'll need to choose between high res (HR) and low res (LR) when selecting a `.zip` to download.the contents of the folder. (This is like, the one time you'll ever _not_ remove & replace instead of overwrite)
    * Scatterer v0.055, from release: https://github.com/LGhassen/Scatterer/releases
    * TUFX v1.0.2.3, from release: https://github.com/shadowmage45/TUFX/releases

## §3: Next Steps
Congrats, you're done. Here's what you should do next: 

1. Consider trying some of the optional installation steps below.
2. Maybe install even more mods from our [Recommended Extra Mod List](Recommended-Extra-Mods).
3. Proceed to [New Career Setup](New-Career-Settings) if you are playing RP-1.
4. Consider some [thoughtful musings](Proper-Care-and-Feeding-of-Your-Install) about your new installation.
5. Finally, scroll back up and locate the wiki sidebar. The "**Getting Started**" section contains a wealth of information for help and instruction. It is recommended that you start by reading through the FAQs and then work your way down through the tutorials and resources. 

## §4: Optional Instructions

### Hide Unconfigured Parts
If you want to clean up your parts list in the VAB, do the following:

1. Make empty folders called `NoNonRO`, `NoNonRP0`, and `NoNonProc` in your `GameData` folder.
    * _Empty folders?? But Neph, how does that work?_ You see, it's quite simple, really. It's magic and we're wizards. (but not very good wizards. you may need to delete ModuleManager.ConfigCache for this to take effect)

### Get the Latest Realism Overhaul
If you want to use the latest updates to RO, do the following: 

2. Go into your `GameData` folder and **COMPLETELY DELETE** the `RealismOverhaul` folder.
3. Install RO from Github branch: https://github.com/KSP-RO/RealismOverhaul
	* If you are unsure how to do this, read this article: [How to Install a Mod From Github](https://github.com/KSP-RO/RP-0/wiki/How-To-Install-a-Mod-From-Github).
	* You only need to put the `RealismOverhaul` folder into your `GameData`, not the `EngineGroupController` folder.

### Install In-Development RP-1
If you want to try the in-development build of RP-1, then follow these steps:

4. Go into your `GameData` folder and **COMPLETELY DELETE** the `RP-0` folder
5. Download the master branch of RP-1 from here: https://github.com/KSP-RO/RP-0
6. Inside the downloaded zip, navigate to the `GameData` folder and copy the `RP-0` folder into your installed `GameData` folder.