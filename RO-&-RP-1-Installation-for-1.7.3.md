Welcome to the installation instructions for RSS, RO, and RP-1 on KSP 1.7.3. 

Please carefully read and follow every word of this detailed guide. RSS/RO/RP-1 is complex and fragile. Not following this guide to the letter will break things and make you very frustrated.

You will be using CKAN as a tool to aid installation. While you're installing really important stuff (RSS/RO/RP-1) CKAN will suggest extra "recommended" and "suggested" mods for you to install along with them. Do **NOT** let it install those mods yet! Instead, write down which ones look interesting, we'll come back to them later.

Again, **DO NOT EVER** allow CKAN to install _recommended_ and _suggested_ mods. When it asks you if you want to install these, deselect all options.

It may also be wise to keep a backup copy before each major set of changes.

### Table of Contents

**1. Main Installation Instructions**

* [Preparing a New Install](#preparing-a-new-install)
* [Realism Overhaul Installation](#realism-overhaul-installation)
* [Realistic Progression One Installation](#realistic-progression-one-installation)
* [Extra Mod Installation](#extra-mod-installation)

**2. [Next Steps](#2-next-steps)**

**3. Optional Instructions**

* [Update Realism Overhaul](#update-realism-overhaul)
* [Install In-Development RP-1](#install-in-development-rp-1)
* [Hide Unconfigured Parts](#hide-unconfigured-parts)

## §1: Main Installation Instructions

**NOTE**: This is a guide for KSP 1.7.3. If you wish to install on KSP 1.6.1, those instructions may be found [here](RO-&-RP-1-Installation-for-1.6.1).

### Preparing a New Install

1. Install a new copy of KSP 1.7.3. Do not try to install on top of your old modded KSP. If this is a Steam controlled copy rename the game directory (in ...Steam/steamapps/common/) so that further changes do not modify your install.
2. Delete all _files_ out of the Ships folder and subdirectories, but leave the _folders_. This is because CKAN is dumb and we need to fix its stupid hangups about things that don't matter.
3. Install CKAN and point it at your new KSP 1.7.3 install.
4. Tell CKAN to allow Compatible KSP Versions of 1.7, 1.6, 1.5, 1.4, and 1.3 [(screenshot)](https://camo.githubusercontent.com/30fe35af11109d24c53925c2b84e887060cca4dc/68747470733a2f2f63646e2e646973636f72646170702e636f6d2f6174746163686d656e74732f3331393835373232383930353434373433362f3533353633303639323130313635323530342f756e6b6e6f776e2e706e67).

### Realism Overhaul Installation
_Note: do **NOT** allow CKAN to install recommendations/suggestions. **NEVER** allow CKAN to install recommendations/suggestions._

5. Via CKAN, install Real Solar System and its dependencies. 
6. Via CKAN, install Realism Overhaul and its dependencies. 
   * Be sure to select FAR Continued.
   * Be sure to select SmokeScreen - Realism Overhaul.
7. Launch KSP and make sure everything works.

### Realistic Progression One Installation
_Note: if you wish to play RP-1, the career mod for RSS+RO, follow these steps. Otherwise, if you wish to play RO without RP-1, ignore steps 8-10 and jump to step 11._
 
8. Via CKAN, install the following: (Again, **DO NOT** let CKAN install recommendations/suggestions!)
    * Click Through Blocker
    * Contract Configurator
    * Custom Barn Kit - RO Build
    * Deadly Reentry Continued
    * DMagic Orbital Science
    * DMModuleScienceAnimateGeneric
    * Firespitter Core
    * Firespitter Resources config
    * Kerbal Construction Time-1.7.3
    * MagiCore
    * Retractable Lifting Surface Module
    * Toolbar Controller
    * Ven's Stock Part Revamp
    * Ven's Stock Part Revamp Core
    * Ven's New Parts


9. Install SXTContinued from Github: https://github.com/linuxgurugamer/SXTContinued
    * Note: You will need to open the newly-installed SXT folder in after installation and double-click on the file Windows_CopyTextures.bat. If you're not on Windows, there should be a bash script. If you're unsure of what (or why) you're doing, read the README in that Github repo.
10. Install RP-1 release from Github: https://github.com/KSP-RO/RP-0/releases
11. Launch KSP and make sure everything works.

### Extra Mod Installation
All those mods you wrote down? All the extra ones on CKAN? Yeah, we're going to go ahead and install them now. But first, read the [Recommended Extra Mod list](https://github.com/KSP-RO/RP-0/wiki/Recommended-Extra-Mods) and see if anything catches your eye. 

_Note: if you are playing RP-1, **READ THE MOD LIST**. Selecting and installing mods from sections 1, 2, and 3 is necessary for the complete RP-1 experience._

 11. Write down a list of all mods that can be installed through CKAN. Make sure you check against the [official extra mod list](https://github.com/KSP-RO/RP-0/wiki/Recommended-Extra-Mods) that they aren't supposed to be installed outside of CKAN. 
     * **NOTE**: This list was written for KSP 1.6.1. While everything *should* also work with 1.7.3, certain mods may require some footwork and creativity on your part to have a functional install. If you do not want to deal with this, please install RP-1 for KSP 1.6.1 instead.
 12. Use CKAN to install all mods that are CKAN-compatible.
 13. Launch KSP and make sure everything works.
 14. Install all the non-CKAN mods. (Don't know how to install a mod from Github? [Here's how.](https://github.com/KSP-RO/RP-0/wiki/How-To-Install-a-Mod-From-Github))
 15. Launch KSP and make sure everything works.
  
**NOTE**: SSTU does not work in KSP 1.7.3. You can get SSTU tanks using ROTanks and some of the engines with ROEngines. (read the above mod list). Also, Community Tech Tree is not compatible. RP-1 uses its own historical based tech tree. This will override CTT and it is best to leave it out.

## §2: Next Steps
Congrats, you're done. Here's what you should do next: 

* Consider trying some of the optional installation steps below.
* Proceed to [New Career Setup](New-Career-Settings) if you are playing RP-1.
* Consider some [thoughtful musings](Proper-Care-and-Feeding-of-Your-Install) about your new installation.
* Finally, scroll back up and locate the wiki sidebar. The "**Getting Started**" section contains a wealth of information for help and instruction. It is recommended that you start by reading through the FAQs and then work your way down through the tutorials and resources. 

## §3: Optional Instructions

### Update Realism Overhaul
If you want to have the most up to date changes for Realism Overhaul, then follow these steps:

 16. Delete the RealismOverhaul folder from your GameData folder.
 17. Download the Master Branch of RO from here: https://github.com/KSP-RO/RealismOverhaul
 18. Inside the downloaded zip, navigate to the GameData folder and copy the RealismOverhaul folder into your installed GameData folder.

### Install In-Development RP-1
If you want to try the in-development build of RP-1, then follow these steps:

 19. Delete the RP-0 folder out of your GameData folder
 20. Download the master branch of RP-1 from here: https://github.com/KSP-RO/RP-0
 21. Inside the downloaded zip, navigate to the GameData folder and copy the RP-0 folder into your installed GameData folder.

### Hide Unconfigured Parts
If you want to clean up your parts list in the VAB, follow these steps:

 22. Make empty folders called NoNonRO and NoNonRP0 in your GameData folder. This will hide parts not configured, respectively, for RO and RP-1 in the VAB/SPH while in career mode. Non-configured parts will still be visible in sandbox mode.
