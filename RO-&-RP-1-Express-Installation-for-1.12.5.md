## §1: Preparing for Installation

1. Move your existing KSP instance(s) to a directory separate from the one that KSP was installed in originally to prevent it from being uninstalled/changed by Steam/PD/Epic.
2. Install a new copy of KSP 1.12.5 (1.12.4 and 1.12.3 are also fine). Do not try to install on top of your old modded KSP. To be absolutely sure, your GameData folder must only have the Squad folder. (and SquadExpansion if you have a DLC)
   * If you purchased KSP through Steam, update to KSP 1.12.5 if you haven't already, and then uninstall and reinstall KSP.
   * If you purchased KSP through the Private Division/KSP Store, get a new download from there. (may not be possible after they shut down the website)
   * If you purchased KSP through the Epic Games store, update to KSP 1.12.5 if you haven't already, and then uninstall and reinstall KSP.
3. Move your new RO/RP-1 KSP instance to a separate directory from the one that KSP was installed in originally to prevent it from being uninstalled/changed by Steam/PD/Epic.
   * For Steam users on Windows, the instance should be moved out of `C:\Program Files (x86)\Steam\steamapps\common\Kerbal Space Program`
   * For Epic Games users on Windows, the instance should be moved out of `C:\Program Files\Epic Games\Kerbal Space Program`
4. [Download CKAN](https://github.com/KSP-CKAN/CKAN/releases/latest) and [point it at your new KSP 1.12.5 installation](https://github.com/KSP-CKAN/CKAN/wiki/User-guide#Adding-game-folders).

## §2: Main Installation

> [!WARNING]
> If you intend to install Sol or RSS-Reborn instead of the officially supported RSS, please follow ballisticfox's [tutorial](https://discord.com/channels/1155248133262024745/1155252072908861601/1489794288224047219) on [their discord server](https://discord.gg/H6JMRyPxpT) to do so. Support for Sol or RSS-Reborn is not present in the [KSP-RO discord server](https://discord.gg/V73jjNd), and they may cause issues with some aspects of RP-1. Blackrack's volumetric clouds are not available in RSS.

<img align="right" width="300" src="https://github.com/user-attachments/assets/9226f213-1b94-4349-9a95-952e7602ae59">

1. Press the "Refresh" button in CKAN.
2. **In CKAN, go to Settings->Compatible Game Versions and check _only_ 1.12.**
3. Via CKAN, select search for and <u>only</u> select **Express Install Realism Overhaul/Realistic Progression 1 (RO/RP-1)**. (make sure it contains Express, if you cannot click this then you have done something wrong and need to reread these instructions)
4. Press green "Apply" button to switch to the Changeset tab.
5. Click Apply again to confirm.
6. You will be presented with a set of Recommended mods. These are the mods we recommend installing with RO/RP-1 and thus they default to being selected. You may, however, choose to deselect any you don't wish to install, though you are encouraged to leave them at the default values. When done, click Continue.

<img align="right" width="400" src="https://github.com/user-attachments/assets/847f50cd-3ab0-47d8-88bd-adfe908d1e31">

7. You will be presented with a choice of graphics level. Choose based on your computer's power level and memory. Medium should work for all but the slowest computers, or those with less than 16 GB of memory. If you have 32 GB of memory or more and a reasonably fast CPU and GPU, select High.
8. You will be presented with a choice of career. You may either select RP-1 (recommended, if you wish to play career as well as sandbox) or No Career.
9. Click Continue again and all your mods will download and install. **NOTE** this will take some time, as even the minimal install involves multiple GB of downloads, and the High-Res choice has considerably more.

## §3: CKAN Popups
* "The following mods have had their metadata changed since last update": Just click "Yes", it will complete very quickly and have little effect.
* "Module Ferram Aerospace Research Continued wants to overwrite the following..." Just click "Yes". It should be fine.

## A brief note on installing other mods
The express install is sufficient for almost all players. We recommend only installing [extra mods](https://github.com/KSP-RO/RP-1/wiki/Extra-Mods-to-Consider) if you've played with the defaults and specifically find them lacking. For now, ASSUME ALL MODS NOT EXPLICITLY MARKED AS COMPATIBLE WITH RSS/RO/RP-1 WILL BE INCOMPATIBLE!

## §4: First Launch of KSP

1. When CKAN is done installing, launch KSP.
2. Your first launch of KSP will take a very long time, and will appear to hang a few times, especially when the progress bar says Loading Expansions. This is normal; a first launch involves creating cached versions of the new planets and various other first time tasks, along with ModuleManager creating a cached copy of all config changes.
3. If you can't close the parallax warning by clicking, try pressing ESC.
4. Once you make it to the main menu, go ahead and set up your settings the way you like. Lastly, create a test sandbox save and poke around to make sure that everything is working.

## §5: Known issues
**This list contains bugs and issues reported by the community. Feel free to edit this section if you find bugs/issues.**

* [EVE doesn't load clouds over Earth as displayed in the main menu.](https://github.com/KSP-RO/RP-1/wiki/New-FAQs#why-does-earth-have-no-atmosphere-in-the-main-menu-screen) This is normal and expected.
* If your game freezes right before loading the main menu, give it time. If it persists more than a few minutes just close it and launch again.
* If you have a Linux installation, you have to start the game from the local game directory, or the game will pick up the wrong physics files (resulting in procedural wings overheating at launchpad and other issues) (Starting from CKAN has worked fine for me, is this still an issue?)
* The Persistent Thrust mod can cause some engines to not produce any thrust. Avoid it.

## §6: Next Steps

Congrats, you're done. Here's what you should do next: 

1. Scroll back up and locate the wiki sidebar. The "**Getting Started**" section contains a wealth of information for help and instruction.
2. Proceed to the Next Chapter of the RP-1 tutorial below, especially if playing for the first time.

[Main Page](https://github.com/KSP-RO/RP-1/wiki/Early-Career-Tutorial) -- [Next Chapter](https://github.com/KSP-RO/RP-1/wiki/New-RP‐1-Career-Settings)