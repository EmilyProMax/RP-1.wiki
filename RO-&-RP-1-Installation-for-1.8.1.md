Welcome to the installation instructions for RSS, RO, and RP-1 on KSP 1.8.1. 

Please carefully read and follow every word of this detailed guide. RSS/RO/RP-1 is complex and fragile. Not following this guide to the letter will break things and make you very frustrated.

You will be using CKAN as a tool to aid installation. While you're installing really important stuff (RSS/RO/RP-1) CKAN will suggest extra "recommended" and "suggested" mods for you to install along with them. Do **NOT** let it install those mods yet! Instead, write down which ones look interesting, we'll come back to them later.

Again, **DO NOT EVER** allow CKAN to install _recommended_ and _suggested_ mods. When it asks you if you want to install these, deselect all options.

It may also be wise to keep a backup copy before each major set of changes.

### Table of Contents

**1. Main Installation Instructions**

* [Preparing a New Install](#preparing-a-new-install)
* [Realism Overhaul Installation](#realism-overhaul-installation)
* [Realistic Progression One Installation](#realistic-progression-one-installation)

**2. Optional Instructions**
* [Hide Unconfigured Parts](#hide-unconfigured-parts)
* [Install Scatterer and RSSVE](#install-scatterer-and-rssve)
* [Install ROFamily Mods](#install-rofamily-mods)

## §1: Main Installation Instructions

_Note: This is a guide for KSP 1.8.1. If you wish to install on a different version, you will need a different guide._

### Preparing a New Install

1. Install a new copy of KSP 1.8.1. Do not try to install on top of your old modded KSP. 

    * **NOTE**: If this is a Steam controlled copy rename the game directory (in ...Steam/steamapps/common/) so that further changes do not modify your install.

2. Delete all _files_ out of the Ships folder and subdirectories (including those inside @thumbs), but leave the _folders_. This is because CKAN is dumb and we need to fix its stupid hangups about things that don't matter.
3. Install CKAN and point it at your new KSP 1.8.1 install.

### Realism Overhaul Installation
_Note: do **NOT** allow CKAN to install recommendations/suggestions. **NEVER** allow CKAN to install recommendations/suggestions._

4. Via CKAN, install Real Solar System and its dependencies. 
5. Via CKAN, install Realism Overhaul and its dependencies. 
   * Be sure to select FAR Continued.
   * Be sure to select SmokeScreen.
6. Launch KSP and make sure everything works.

### Realistic Progression One Installation
_Note: if you wish to play RP-1, the career mod for RSS+RO, follow these steps. Otherwise, if you wish to play RO without RP-1, ignore steps 8-10 and jump to step 11._

7. Tell CKAN to allow Compatible KSP Versions of 1.8, 1.7, 1.6, 1.5, 1.4. 🚧 SCREENSHOT NEEDED HERE 🚧 
8. Via CKAN, install Realistic Progression One and its dependencies. 
9. Close CKAN, then go into your GameData folder and COMPLETELY DELETE the RP-0 folder.
10. Install RP-1 1.8-TEST branch from Github: https://github.com/KSP-RO/RP-0/tree/1.8-TEST
11. Launch KSP and make sure everything works.

## 2: Optional Instructions

### Hide Unconfigured Parts
If you want to clean up your parts list in the VAB, follow these steps:

12. Make empty folders called NoNonRO, NoNonRP0, and NoNonProc in your GameData folder. 🚧 NONONPROC PR HASN'T BEEN MERGED YET 🚧

### Install Scatterer and RSSVE
Download and install:

* RSSVE 1.7.3-RC1: https://github.com/KSP-RO/RSSVE/releases/tag/1.7.3-RC1
* EVE 1.8.0-2: https://github.com/WazWaz/EnvironmentalVisualEnhancements/releases
* K3SP 6.1.2 Beta 3: https://github.com/c1usta/KS3P/releases
* Scatterer 0.55: https://github.com/LGhassen/Scatterer/releases

### Install ROFamily Mods
Download and install:

* ROLib from master: https://github.com/KSP-RO/ROLibrary/tree/1.8
* ROEngines from master: https://github.com/KSP-RO/ROEngines
* ROCapsules from master: https://github.com/KSP-RO/ROCapsules
* ROTanks from master: https://github.com/KSP-RO/ROTanks