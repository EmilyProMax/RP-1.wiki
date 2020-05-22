If no link is provided for a mod, it is available via CKAN. Remember, when setting up a new install, only add non-CKAN mods after you've installed all CKAN mods. If there's a link, use it; either it's not on ckan, or ckan will give you the wrong version.

This mod list was originally written for v1.6.1, and is up to date for v1.7.3. We are currently updating it for v1.8.1.

**NOTE**: If you don't know how to install non-CKAN mods, [***read the simple guide***](https://github.com/KSP-RO/RP-0/wiki/How-To-Install-a-Mod-From-Github)!

### Table of Contents

**1. [Essential Add-ons](#1-essential-add-ons)**

**2. [Essential Parts Mods](#2-essential-parts-mods)**

**3. Essential Gameplay Overhauls**

* [Gravitation](#Gravitation)
* [Communications](#Communications)
* [Engine Reliability](#Engine-Reliability)
* [Life Support](#Life-Support)

**4. [Major Gameplay Additions](#4-major-gameplay-additions)**

**5. [Pretty Graphics & Sound Mods](#5-pretty-graphics--sound-mods)**

**6. Other High-Quality Parts Mods**

* [Engine Mods](#Engine-Mods)
* [Rocket Parts](#Rocket-Parts)
* [Misc Parts](#Misc-Parts)

**7. [Quality-of-Life Mods](#7-quality-of-life-mods)**

**8. [The Blacklist: Mods to Avoid](#8-the-blacklist-mods-to-avoid)**

_Note: this mod list is intended as a menu, not a bucket list. While installing the mods from sections 1, 2, and 3 is _highly_ recommended, trying to install everything at the same time will likely cause a mess._

## §1: Essential Add-ons
_Note: you really ought to install all of these if you want the full RP-1 experience as intended by the developers._

* RSS DateTime Formatter - Displays dates as properly-formatted dates, e.g. "4 October, 1957". Without this, dates will be displayed in the stock "Day 23 Year 3" format.

* [KSPWheel](https://github.com/shadowmage45/KSPWheel/releases), *from github release* - Make wheels work better.

* Persistent Rotation - Persistent rotation through timewarp and for unloaded vessels. Doesn't just add challenge, it's fairly critical for executing some historical missions (and thus, can be very helpful in the early game). Examples include spin-stabilized lunar orbiters like the US launched in the early 1960s.

  * __NOTE__: Principia users shouldn't install this because rotation is handled by Principia itself.

* Mechjeb - Besides the CRITICALLY ESSENTIAL dV/staging readouts in the VAB (both stock and KER's dV calculations fail when modeling real fuels), Mechjeb's PVG (Primer Vector Guidance), developed for RSSRO/RP-1, is an extremely powerful tool for optimally guiding your rockets into orbit. PVG isn't perfect, but it's close to it. 
  * For best results, install the Mechjeb PVG Dev version by [going in your CKAN settings](https://github.com/MuMech/MechJeb2#via-ckan) and adding Mechjeb-Dev as a metadata source before installing it.
  * Do read the article in the sidebar. It's clearly-written, quite comprehensive, and is designed to help you use PVG correctly and not ask it to do things it can't or shouldn't do.

* KRASH - Test fly your rockets without using precious time and money to build them. KRASH lets you simulate your designs from the VAB. 

  * __NOTE__: Default simulation prices are far too expensive for RP-1 balance. Either set them to free or copy over the [RP-1 recommendations](https://github.com/KSP-RO/RP-0/blob/master/GameData/RP-0/KRASH_Settings.cfg).

## §2: Essential Parts Mods
_Note: while none of these are required, the game is balanced around using procedural parts rather than prebuilt ones. Installing at least the first three mods is strongly encouraged. Most of the remainder are new additions by the KSP-RO team for 1.6.1 that make your procedural spacecraft very very pretty looking without having to hunt down myriad conflicting mods._

* Procedural Parts - Procedural tanks, decouplers, and structures. Very important, even with ROTanks. New Procedural Parts works with Textures Unlimited but if you want to use legacy textures, some good texture packs include MainSailor's complete, Ven's Revamp Style, Saturn/Nova pack, Hazard Tanks, Freedom Textures, and Basic Procedural Textures (most available from CKAN).

* B9 Aerospace Procedural Wings (Fork) - Very important for building sounding rockets with good fins. (tip: when resizing, right-click on slider buttons for finer control).

* Procedural Fairings - Virtually required to get your payload into space through the realistic FAR-modeled atmosphere. Fairing shapes can be fully customized and now you can configure fairing colors and textures just as you could in ROTanks.
  * You may want to add "Procedural Fairings - For Everything!" for some extra textures

* ROTanks - Implements the detailed, deeply-customizable SSTU tank models in RO. Uses TextureReplacer for full color configuration.
    * If modular tanks are invisible in the VAB, it's probably because TexturesUnlimited was installed incorrectly through CKAN. Reinstall it [from the github](https://github.com/shadowmage45/TexturesUnlimited).

* ROCapsules - Collects the best capsules together in one mod and ensures they are properly configured and balanced for RP-1.

* ROEngines - Provides a good selection of engines with nice models borrowed from other mods; hides duplicate engines from other installed mods. 
    * __NOTE__: You will need B9PartSwitch and Patch Manager; it is easiest to install them via CKAN.
    * Wait, [I don't want to remove all my engines](https://github.com/KSP-RO/ROEngines#where-are-my-parts)!

* [Restock](https://github.com/PorktoberRevolution/ReStocked/releases), *from github release* - Remodels all stock-derived parts, looks way better. **Note the proper versions below**.

   * __NOTE__: Conflicts with Ven's Stock Revamp, a dependency of RP-1; so some hoops are involved.
   * For KSP 1.6: install **ReStock 0.1.3** from Github. Then delete GameData/VenStockRevamp and replace by [this version](https://github.com/PhineasFreak/DocBin/raw/5d8f2f8223fc40fffad6d58cda8c72b865b3ee54/DocBin/VenStockRevamp_v2.0.1.zip) (🚧 FIXME: dead link! 🚧)
   * For KSP 1.7: install **ReStock 0.1.4** from Github. You should already have VSR 1.13.0 from CKAN; delete GameData/VenStockRevamp/PathPatches and GameData/VenStockRevamp/Squad/data
   * Restock versions meant for KSP 1.8+ are currently unsupported by RO.


## §3: Essential Gameplay Overhauls
_Note: while Principia may be too big of a departure from the simple stock system for some to stomach, it is STRONGLY recommended that you decide on mods to handle communications, engine reliability, and life support. Playing without these restrictions is an entirely different game than is intended for RP-1._

### Gravitation
* [Principia](https://github.com/mockingbirdnest/Principia#principia), *check the README* - Replaces stock's patched conics approximation of celestial gravitation with a much more substantial n-body model, enabling Lagrange points, syn-synchronous orbits, and perturbation due to mascons. 

  * Reading the Principia wiki (linked in the sidebar) is highly recommended.
  * Because Principia is written in C++, not in C#, you can't install it like other github mods. Click the link, scroll down to the readme, and follow the download instructions.

### Communications
*Do NOT install RemoteTech and RealAntennas together.*

* RemoteTech - RemoteTech has historically been the comms system that is the best balanced and structured for RP-1. However, it is a _major_ source of lag, especially if you have any amount of debris. RemoteTech models signal delay due to the slow speed of light, something absent from RealAntennas.

* RealAntennas - RealAntennas is a newer mod that extends the stock comms system with a realistic model of radio communications. It is much more flexible and less laggy than RemoteTech, and rather than being the RT "you cannot communicate/you can communicate" binary, RA data rates decrease with distance until transmission with your probe is finally too low to track. 
  * Documentation can be found in the sidebar. 

### Engine Reliability
*Do not install both mods. Choose one. A deeper comparison of both can be found in the sidebar.*
* TestFlight - Tracks rated engine burn times and enables engine failures. Engine reliability improves as you accumulate flight data (du). As you fly more engines and especially if they suffer failures, you gather flight data. TestFlight is older, somewhat more complex, and tends to be a greater source of lag. To gather additional data on engines you may hire research teams in the VAB. 

* [TestLite](https://github.com/ec429/TestLite), *from master branch* - TestLite does the same things as TestFlight, but is newer and more lightweight with added features and slighly different balance. Data can only be accumulated by flying engines, but you can enable "Extra Telemetry" to increase the data gathered during regular operation and in case of failure. Reliability can be improved on individual engines by enabling "Additional Pre-Flight Checks." 
  * 🚧 Has not been officially recompiled for 1.8.

### Life Support
*Don't try to use both of these in one install.*
* TAC Life Support - As in Real Life (tm), astronauts need oxygen, water, food and other necessities to stay alive. TACLS is a dedicated life support mod, and is recommended if that's all you want.
  * 🚧 Untested in 1.8.

* Kerbalism, with the "Kerbalism - Realism Overhaul Config" (otherwise known as [ROKerbalism](https://github.com/Standecco/ROKerbalism)) - a much broader mod than TACLS. While Kerbalism also makes your astronauts require oxygen, water, and food, Kerbalism additionally converts science experiments into ongoing processes that take time to complete, models power draw on unloaded vessels, tracks radiation exposure, crew mental stability, and much more than simple air/food/water requirements. 
  * More information about ROKerbalism's changes to science can be found in the sidebar. 

## §4: Major Gameplay Additions
* [SPE](https://github.com/ec429/SPEngine), *from master branch* - Simple Procedural Engines. Much more significant than just a parts mod. Basically allows you to make bigger (and more expensive) or smaller (and cheaper) versions of about two dozen engine classes. Helps to avoid being railroaded into the same set of rocket designs every game by the launchpad tonnage limits. A few configs (notably the peroxide engines) go in a slightly alt-hist direction later in the tech tree.
  * 🚧 Untested in 1.8.
* SCANsat - Create maps for the planetary bodies to find biomes and see height maps. More information can be found in the sidebar.
  * __NOTE__: SCANsat adds a slew of extraneous contracts to your game. RP-1 will add its own when it detects that SCANsat has been installed. To avoid duplicates, make sure you disable the SCANsat contract pack in the difficulty settings for your new game.
* kOS - A scripting utility for your rockets. Extremely powerful and very useful. Has extensive documentation (linked in the sidebar) and a very helpful Discord server.
* KSC Switcher - Allows you to change your launch site from the default (Kennedy Space Center).
* Semi-Saturable Reaction Wheels - Nerfs reaction wheels to be more realistic.

## §5: Pretty Graphics & Sound Mods
* Scatterer + RSSVE.
   * __NOTE__: RSSVE is special. You can't install it like other github mods, so make sure you **EXACTLY** follow the linked instructions to install. The guide is in the sidebar if you need to find it later. 
      * For 1.7.3 follow the instructions at [this link](https://github.com/KSP-RO/RSSVE/wiki/Installation-Guide). 
      * For 1.8 follow the instructions in the [1.8 RP1 install guide](https://github.com/KSP-RO/RP-0/wiki/RO-&-RP-1-Installation-for-1.8.1#visual--sound-mods). - Makes everything beautiful. Adds clouds, atmospheric effects, purdy sunrises/sunsets, etc. 
* PlanetShine - Reflects light back onto your vessel from nearby planets, giving you that blue glow around the Earth and that red one around Mars.
* [KSP-EngineLight](https://github.com/tatjam/KSP-EngineLight/releases), *from github release* - Makes engines light up nearby surfaces when firing. Don't use Engine Lighting Relit, it produces terrible log spam. 
  * 🚧 Seems to produce horrible log spam in 1.8 for either version.  
* [KS3P](https://github.com/c1usta/KS3P/releases), *from c1usta's fork, v6.1 patch 1* - Beautiful, lightweight post-processing. Press Alt+3 to access the in-depth options menu.
  * __NOTE__: Doesn't work well in 1.8, use [TUFX](https://forum.kerbalspaceprogram.com/index.php?/topic/192212-19x-tufx-post-processing/) instead.
* Distant Object Enhancement, RSS Conf: Makes ships and distant planets look better.
* CollisionFX-Updated - Sparks and stuff when you bash into things. Can be a source of log spam.
  * 🚧 Untested in 1.8.
* Oinker's Skybox - Makes the sky dark and the stars pretty. Requires TextureReplacer (not TextureReplacerReplaced!). 
* [Audio Muffler](https://github.com/SerTheGreat/Audio-Muffler-Redux), *from master branch* - Makes audio fade out as you enter vacuum. Can be very CPU-intensive.
* [Rocket Sound Enhancement](https://github.com/Gordon-Dry/RocketSoundEnhancement/tree/additional-effects), *from the linked branch* - Improves audio effects of rocket engines.
  * 🚧 Untested in 1.8.
* [Docking Port Sound FX](https://forum.kerbalspaceprogram.com/index.php?/topic/113390-16x-docking-sounds-v211227690-10716/), *from the forums* - Adds sound effects to docking. Check the thread for alternative sounds.
  * 🚧 Untested in 1.8.
* [Real Chatterer](https://forum.kerbalspaceprogram.com/index.php?/topic/183083-real-chatterer-v05-173-real-clips-for-chatterer-0997/), _from the forums_ - Replaces kerbal gibberish normally played from the Chatterer mod with recordings from real astronauts during their historical missions. Requires Chatterer by Athlonic, which can be installed through CKAN.
  * 🚧 Untested in 1.8.
* [Soundtrack Editor](https://forum.kerbalspaceprogram.com/index.php?/topic/191467-173-18x-soundtrack-editor-forked/) _from the forums_ - Allows you to add and remove music from the game, and set up playlists which decide when each song plays. 
  * [RedStapler's music pack + playlist](https://spacedock.info/mod/2075/Red%20Stapler%27s%20Music%20Melomania%20Mod%20(RSMMM)) has a large variety of thematically appropriate tunes and ambient sounds ready to go. Be sure to read and follow the installation instructions. Use the latest version of SpaceTux Libraries (dependancy), the 1.8.x version is compatible with 1.7.3.

## §6: Other High-Quality Parts Mods

### Engine Mods
_Note: Here's a VERY frequently asked question: How do I play with the BE-4/Raptor & other modern engines? Answer: you install ROMods. Review the [Essential Parts Mods](#2-essential-parts-mods) section before you start installing other part mods & bloating your installation needlessly._
* RealEngines - Very good selection of high quality Russian, Ukranian and US engines. All of those have been integrated into ROEngines.
  * 🚧 Untested in 1.8.
* FASA - US mod with many parts that cover the era from Explorer to Apollo (one of the best supported mods, has basically every part added into RP-1)
* Bluedog Design Bureau - Updated US mod that recreates the era from Explorer to Apollo with a more stockalike approach (large number of parts, not all supported yet, but the engines are).
* Forgotten Real Engines - Some lesser known historical engines really well done.
* Niche Parts - Very useful smaller engines that fit niche categories.
  * 🚧 Untested in 1.8.
* Soviet Engines Pack - Old pack, but still has nice engines, might have been mostly replaced by RealEngines though.

### Rocket Parts
* FASA - We mention it here again because of the large number of historical and beautiful rocket fuselages it adds to the game. 
  * __NOTE__: FASA will really increase your load times!
* Real Scale Boosters - Replica versions of Saturn to modern era of real world rockets. Well done and features many rockets from US and India as well.
  * 🚧 Untested in 1.8.
* Taerobee - Stockalike versions of Aerobee and V-2 Rockets. Useful for the early game.

### Misc Parts
* Coatl Areospace, aka ProbesPlus! - Adds a modest number of useful small parts suited for probes and unmanned landers.
* Hullcam - Allows you to lock the view to a camera mounted on your rocket for Saturn V and SpaceX style shots.
* InternalRCS - A pack that adds a number of small configurable RCS parts that mount flush with your rocket's body ala the Space Shuttle's [orbital maneuvering system](https://howthingsfly.si.edu/sites/default/files/image-large/Shuttle_front_RCS_lg.jpg). 

## §7: Quality-of-Life Mods
* AtmosphereAutopilot - Makes flying planes a lot easier and more fun
* Extended information about scientific experiments in VAB - Does exactly what it says on the tin. Since RP-1 rebalances science collection, this might come in useful so you don't add useless experiments to your probe.
  * 🚧 Untested in 1.8.
* Kerbal Alarm Clock - Integrates with KCT and several RP-1 features to stop warp on alarms. Almost required for deep-space missions.
* Kerbal Engineer Redux - Get all of the important readouts on your vessel. dV calculations are not as trustworthy as MechJeb, but KER adds a number of useful overlays to the VAB. 
* Kerbal Renamer - Rename the Kerbals to more human sounding names.
* Hangar Extender - In order to make the size rockets you will need for some larger missions, this is a must.
* [Historian](https://github.com/Aelfhe1m/Historian-Expanded/releases/tag/1.3.3), *from github release* - Adds an informative and RO-integrated HUD/infobar to your screenshots. Highly configurable.
  * 🚧 Untested in 1.8.
* [Hyperspace](https://forum.kerbalspaceprogram.com/index.php?/topic/172841-14-16-hyperspace-load-ksp-faster-on-hdd-or-not/), *from github release, read the link* - Can improve KSP startup time if you have slow storage or not much memory.
* Janitors Closet - RO and RP-1 have a LOT of parts when you have the parts mods. Use this to clean up your VAB and SPH to make building your crafts easier. Use Alt+click to hide specific parts, such as hiding all propeller engines in the VAB.
* Kronal Vessel Viewer - Generates crisp orthorhombic projected images of your rockets. You might have to fiddle with your DirectX settings to get it working right.
  * 🚧 Untested in 1.8.
* NEBULA Decals - A nice decal mod. Requires only a little bit of configuration to add custom decals. You'll need Tweakscale to make full use of it. Tweakscale isn't generally recommended for use with RO, but if you're cautious about what you tweak you should be fine.
* Project Manager - Automatically numbers your missions and renames vessels to match. (Note: this breaks MechJeb's per-Vessel settings)
* RCS Build Aid - Balance of thrusters is even more important at this scale. RCS Build Aid helps visualize the forces and torques your RCS and engines exert on your rocket.
* Science Situation Info - Very useful mod that tells you the different places the science parts can be used. With the new science system in RP-1, this is very useful. Not required if you're using Kerbalism, science parts will automatically collect science where it is available.
  * 🚧 Untested in 1.8.
* Ship Manifest - This makes it easier to access the various parts of your ships and to keep track of stored science and life support resources.
  * 🚧 Untested in 1.8.
* NavHud - Full-screen navball overlay. Helps a lot with lining up planes for a runway landing and also has alignment indicator for docking.
* WASD Editor Camera - A very different way to move around in the VAB and SPH, but can make crafting large and complex crafts much easier.
  * 🚧 Untested in 1.8.
* AECS Motion Suppressor - prevents your control surfaces and aerobrakes from moving in space, also engine gimbal would no longer work if the engine itself is turned off.
* BetterBurnTime - adds a nice pack of additional functions such as: time to closest approach of the targeted ship, maneuver burn time (especially useful for low TWR stages and which have some fuel leftover), time until you hit the atmosphere of a planet, rough estimate until impact for vacuum bodies, the difference between Geostationary orbit and yours and some other.
* Editor Extensions Redux - allows you to place up to 20 symmetric parts instead of standard 8, adds more different angles like 1/5/15/45/60/90 degrees instead of stock 25 degrees.
* Warp Everywhere - adds additional really fast timewarp levels (physical timewarp stays the same, 4x maximum) as some people may consider stock timewarp too slow for RSS.
* Werner Checklist Continued - adds a checklist to the VAB that detects if certain parts are on your vessel and also adds a pre-flight checklist that you can access while on the pad and in flight. It helps you remember to add certain parts to your vessel such as solar panels, rcs, parachutes, and other parts before you launch and having to revert or scrub a launch.The RP1 config can check for example, if you have enough payload on your spacecraft for the contract you're aiming to do. The RP1 config is configured to work with RA,RT, and ROKerbalism. Download the mod through CKAN or from the forum page and install the RP1 config from the release or master branch from [here](https://github.com/RurouniDonut/KSP-RP1-Werner-Checklist-Config). 
  * 🚧 Untested in 1.8.
* Precise Node - Adds a UI when you place a meneuver node allowing for a more precise node settings up to 1 hunderdth. KSP has it's own similar thing, but you may like this one more.
  
   *Note: Don't install Precise Node and Principia together. Principia completely replaces the function of this mod.*

## §8: The Blacklist: Mods to Avoid
The following is a list of mods, which, despite being commonly recommended for use with RSS/RO/RP-1 (even by CKAN), you may not want to install after all.

* RaiderNick's Mods (US/Soviet Solar Panels, Soviet Probes, US Probes, etc.) - RN has a LOT of mods that are faithful replicas of real world parts. Please consider using them if you are playing with RO only (no RP-1). However, RaiderNick has stated that he does not wish for his parts to be used in career, he has marked his mods as incompatible with ROCapsules and ROEngines, and it has been reported that using US Probes in 1.8 breaks RP-1's contract system ([related bug report](https://github.com/KSP-RO/RP-0/issues/1245)). Similar mods may do the same. Install with caution alongside RP-1.
* RSSRunwayFix - A fantastic mod, but no need to install it any more! Now it's baked into RSS.
* SSTU - Under no circumstances should you consider using SSTU. It simply doesn't work nor will it ever with RP-1. ROTanks provides some of the functionality you're looking for.
* Stage Recovery - Throws off early-game balance, spams your log, adds lag. Don't use it.
* Textures Unlimited Recolor Depot (TURD) - Basically useless in RP-1, as you will use mostly Vens or SXT parts, which this mod doesn't touch. Completely useless if you are using ReStock. Not a hard blacklisting, but generally not worth the extra load times.  