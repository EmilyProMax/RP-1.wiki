# **WORK IN PROGRESS!**
**Not for general consumption. Very likely has various issues. Only follow these steps if you know what you're getting yourself into and want to provide useful feedback to the dev team. Otherwise please follow the [KSP v1.10.1 Express Installation Guide](RO-&-RP-1-Installation-for-1.10.1) instead.**

## §1: Preparing for Installation

1. Install a new copy of KSP 1.12.3. Do not try to install on top of your old modded KSP.
   * in Steam, select 1.12.3 by selecting _None_ in the beta versions list, since 1.12.3 is the latest 
2. Install CKAN and point it at your new KSP 1.12.3 installation.
3. Open CKAN settings and mark KSP versions 1.10, 1.11, and 1.12 (needed for 1.12.2 mods!) as compatible.

## §2: Known issues
**This list contains bugs and issues reported by you, the community. Feel free to edit this section if you find bugs/issues.**

* SXT parts are [missing textures](https://media.discordapp.net/attachments/620690446540341261/908675790252699698/unknown.png), which can be fixed by running the Windows_CopyTextures.bat in the SXT folder
* ~~Stock thruster blocks are missing, which can be fixed by retrieving the rcsBlockRV-105_v1 folder from the zDeprecated parts folder and putting it back where it formerly was in Squad/Parts/Utility~~
* RSSVE works better and without an error message if you retrieve the version file and dll from the [RSSVE Dev 1.12 branch](https://github.com/KSP-RO/RSSVE/tree/1.12) and overwrite their 1.10.1 equivalents
* Leave the version of Scatterer installed as part of the RP-1 Express install (0.0772) alone. A recent build of scatterer broke something that RSSVE leverages, so the Express Install installs the last compatible version.

## §3: Main Installation

1. Via CKAN, select search for and select **Realistic Progression One (RP-1) Express Install**.
2. Press green "Apply changes" button to switch to the Changeset tab.
3. Click Apply again to confirm.
4. You will be presented with a set of Recommended mods. These are the mods we recommend installing with RO/RP-1 and thus they default to being selected. You may, however, choose to deselect any you don't wish to install, though you are encouraged to leave them at the default values. When done, click Continue.
5. You will be presented with a choice of graphics level. Choose based on your computer's power level and memory. Medium should work for all but the slowest computers, or those with less than 8GB of memory. If you have 16GB of memory or more and a reasonably fast CPU and GPU, select High. Click Continue again and all your mods will download and install. **NOTE** this will take some time, especially for the High-Res choice which involves multiple GB of downloads.
6. After the installation is complete, you will need to replace some mods with the versions linked below to get patches for KSP 1.12. Simply delete the current folder in `GameData` and replace with the patched version for each mod.

## §4: Manual downloads

1. https://github.com/KSP-RO/RP-0/archive/refs/heads/master.zip

2. https://github.com/KSP-RO/RealismOverhaul/archive/refs/heads/master.zip

## §5: First Launch of KSP

1. Launch KSP.