This guide skips most mods that are installed by default when you [install RO/RP-1](https://github.com/KSP-RO/RP-1/wiki/RO-&-RP-1-Express-Installation-for-1.12.5). If you have not installed RO/RP-1 using that guide, please do so first before returning here.

_**The base installation includes everything you need to play RP-1, so please try a career or two using just those mods before branching out (unless you are already familiar with Principia, in which case grab Principia alone as an additional mod).**_

Seriously! If you're looking at the end of the tech tree and wondering why so many tech nodes are empty, it's because **<u>most players never get there</u>**! First-time players usually take about a real-life year to get to the point of landing humans on the moon, and even for the most [experienced speedrunners](https://discord.com/channels/319857228905447436/1409180008899018872/1492971353282969752) it still takes several months. Having mods you will never use until a year into your playthrough is just wasting your time spent in loading screens.

**NOTES**:
* Some of these mods may already be in your install if you used the Express Install and downloaded its required/recommended mods, please don't try to download a mod twice!
* Unless otherwise mentioned, ***install all mods through CKAN***. This will ensure you have the most up-to-date version possible, and that all dependencies are correctly installed.
  * Some of these mods cannot be installed by CKAN. If you don't know how to install non-CKAN mods, [***read the simple guide***](https://github.com/KSP-RO/RP-1/wiki/How-To-Install-a-Mod-From-Github)! Remember, when setting up a new install, only add non-CKAN mods after you've installed all CKAN mods.

### Table of Contents

**1. [Principia](#1-principia)**

**2. [Major Gameplay Additions](#2-major-gameplay-additions)**

**3. [Pretty Graphics & Sound Mods](#3-pretty-graphics--sound-mods)**

**4. [Other High-Quality Parts Mods](#4-other-high-quality-parts-mods)**

* [Rocket Parts](#Rocket-Parts)
* [Misc Parts](#Misc-Parts)

**5. [Quality-of-Life Mods](#5-quality-of-life-mods)**

* [External Tools](#External-Tools)

**6. [The Blacklist: Mods to Avoid](#6-the-blacklist-mods-to-avoid)**

**7. [Unlisted Mods](#7-unlisted-mods)**

* [RO](#RO)
* [RP-1](#RP-1)

_Note: this mod list is intended as a menu, not a bucket list. Trying to install everything at the same time will likely cause a mess._


## §1: Principia
* [Principia](https://github.com/mockingbirdnest/Principia#principia), *Requires Manual Install, check the README* - Replaces stock's patched conics approximation of celestial gravitation with a much more substantial n-body model, enabling Lagrange points, sun-synchronous orbits, and perturbation due to mascons.

  * Reading the Principia wiki (linked in the sidebar) is highly recommended.
  * Because Principia's authors didn't publish the mod to Github Releases page, you can't install it like other GitHub mods. Click the link, scroll down to the readme, and follow the download instructions.
  * Highly eccentric/inter-planetary trajectories will likely be changed after installing Principia, be warned.

## §2: Major Gameplay Additions
* [kOS](https://forum.kerbalspaceprogram.com/index.php?/topic/165628-ksp-112x-kos-v1400-kos-scriptable-autopilot-system/) - A scripting utility for your rockets. Extremely powerful and very useful. Has extensive documentation (linked in the sidebar) and a very helpful Discord server.
* [RSS Origin](https://github.com/CharonSSS/RSS-Origin/wiki/Installation-Guide) - A set of mods that all modify RSS. The "CelestialsPack" can add hundreds of new celestial bodies to RSS. **Read their Wiki first, as there are a fair amount of warnings that you will need to be informed about before downloading.**
* [Sol](https://github.com/RSS-Reborn/Sol-Configs/wiki) - A replacement of RSS that has better graphics and has configurations for Blackrack's (paid) Volumetric Clouds. Do not install this in the middle of a save, and do not ask for questions regarding it in the RSS/RO server. (ask instead in [ballisticfox's server](https://discord.gg/H6JMRyPxpT))
* [Test Lite](https://forum.kerbalspaceprogram.com/index.php?/topic/182244-*) - **Not recommended in RP-1 due to balance reasons, but still compatible**. A lightweight **replacement** to the Test Flight mod (<u>must uninstall Test Flight if using Test Lite</u>), best known for its Deterministic Mode that removes the random chance of engines failing and replaces it with them immediately failing at rated burn time plus 5 seconds. Useful if you are frustrated with Test Flight's randomness.

## §3: Pretty Graphics & Sound Mods
* CanaveralPads - This mod adds many historical and modern real life launch sites for areas around Cape Canaveral. Also included with the High Graphics Express Install.
* [Chatterer](https://forum.kerbalspaceprogram.com/topic/83290-112x-chatterer-v0999-keep-talking-20-mar-2020/)/[Chatterer Extended](https://forum.kerbalspaceprogram.com/topic/160545-142-chatterer-extended-more-kerbalized-chatter-for-chatterer-v06/) - Adds realistic beeps and SSTV ambiance noise to your missions, along with nonsensical chatter if you have Kerbals on board.
* [Custom Parachute Message](https://forum.kerbalspaceprogram.com/topic/200770-112x-custom-parachute-message-encode-message-to-your-parachute-just-like-perseverance-v101/) - Adds the [Perseverance](https://en.wikipedia.org/wiki/Mars_2020) parachute shader to all RealChute parts (except for the Stack Chute) and allows you to customize the parachute with text, coordinates, and colors.
* [Deferred](https://github.com/LGhassen/Deferred) - This mod adds deferred rendering support to KSP. Deferred rendering decouples geometry rendering from lighting, allowing for more modern lighting techniques to be used, and better lighting performance with many light sources. These updates allow for much more realistic metallic textures, ambient occlusion, and native planetshine.
* [Docking Port Sound FX](https://forum.kerbalspaceprogram.com/index.php?/topic/113390-112x-docking-sounds-v2113-1302023/) - Adds sound effects to docking. The thread also contains alternative sounds.
* [Pood's Milky Way Skybox](https://forum.kerbalspaceprogram.com/topic/169919-13-112-poods-skyboxes-v130-17th-jan-2019/) - One of three skyboxes by Poodmund, this one closely resembles the real night sky.
* [RP-1 TechTree Kompacted](https://forum.kerbalspaceprogram.com/topic/220632-1125-rp-1-techtree-kompacted-15-can-be-added-and-removed-from-save-game/) - A mod that visually rearranges the RP-1 tech tree and adds colors to make it easier to read, but does not change the actual order of getting these technologies.
* [TUFX](https://forum.kerbalspaceprogram.com/topic/192212-19x-tufx-post-processing/) - A post-processing mod that allow you to apply several effects to your game, for giving a cinematic, photorealistic, or even cartoonish look to your game. This mod has default profiles but you can easily install other ones or create your own.

## §4: Other High-Quality Parts Mods

### Rocket Parts
Although ROEngines will provide most of the engines you could ever want for your RP-1 career, here are a few mods that offer new options. Do note that almost all of these are only relevant in the mid-to late game (post 1970), so if you're playing RP-1 rather than RO, it may make sense to wait to install these.
* [Cryo Engines](https://forum.kerbalspaceprogram.com/index.php?/topic/106089-112x-cryogenic-engines-liquid-hydrogen-and-methane-rockets-jan-22-2022/) - This mod pack includes many current and near future methalox and hydrolox engines, such as Vulcain 2, LE-9, RL-60, STBE-3, Raptor, and Avio M10.
* [Kerbal Atomics](https://forum.kerbalspaceprogram.com/index.php?/topic/130503-112x-kerbal-atomics-fancy-nuclear-engines-january-22%C2%A02022/) - Although not fully configured, this mod pack provides some more exotic NTR options, such as liquid-core NTRs and the Low-Pressure NTR.
* [Kerwis Chinese Aerospace Pack](https://forum.kerbalspaceprogram.com/topic/205073-18x-112x-kerwis-chinese-aerospace-pack-relastic-chinese-spacecraft-and-launch-vehicles-v111wip/) - A small but very high quality modpack containing engines for the Long March series of rockets.
* [Near Future Launch Vehicles](https://forum.kerbalspaceprogram.com/index.php?/topic/155465-most-112x-near-future-technologies-august-26/) - Although not fully configured, this mod pack provides many modern booster engines, such as the RD-701/704, AR-1, RS-84, and STBE-1, and TR-107.
* [Near Future Launch Propulsion](https://forum.kerbalspaceprogram.com/index.php?/topic/155465-most-112x-near-future-technologies-august-26/) - This mod pack contains a wide variety of ion engines.
* [ROEngines Extended](https://github.com/Capkirk123/ROEngines-Extended) - A quick and dirty mod that clones existing ROEngines parts to create some more obscure engines, including the AR-22, RD-263, RL-200, RS-44, and RS-76.
* [Rocket Motor Menagerie](https://forum.kerbalspaceprogram.com/topic/202266-112x-rocket-motor-menagerie-v110-stockalike-engine-pack/) - This mod contains a decent amount of RS-25 variants and other similar FRSC (fuel-rich staged combustion) engines.
* [Stockish Project Orion](https://forum.kerbalspaceprogram.com/topic/192855-18x-111x-stockish-project-orion-v182-update-12292020/), *Requires Manual Install* - Ol' Boom Boom. Adds parts for the USAF Orion and a Medusa drive.

### Misc Parts
Various high-quality parts mods that provide unique parts for your RP-1 career.
* [Hullcam](https://forum.kerbalspaceprogram.com/index.php?/topic/145633-1111-hullcam-vds-continued/) - Allows you to lock the view to a camera mounted on your rocket for Saturn V and SpaceX style shots.
* [InternalRCS](https://forum.kerbalspaceprogram.com/index.php?/topic/172990-13x-14x-internal-rcs/) - A pack that adds a number of small configurable RCS parts that have depth mask support, meaning they mount flush with your rocket's body like the Space Shuttle's [orbital maneuvering system](https://howthingsfly.si.edu/sites/default/files/image-large/Shuttle_front_RCS_lg.jpg). (some models within ROEngines's Modular RCS (notably those from Restock) are also capable of doing the same thing)
* [Kerbal Foundries2](https://forum.kerbalspaceprogram.com/topic/155056-18x-kerbal-foundries-continued-tracks-wheels-and-gear/) - Adds more landing gear (mostly wheels) for planes.
* [Near Future Aeronautics](https://forum.kerbalspaceprogram.com/index.php?/topic/155465-most-112x-near-future-technologies-august-26/) - Adds jet engines, very large and very small, including the GE4 and deployable VTOL liftjets.
* [Near Future Construction](https://forum.kerbalspaceprogram.com/index.php?/topic/155465-most-112x-near-future-technologies-august-26/) - Adds various constellation-inspired large structural parts for large ships or space stations.
* [Near Future Electrical](https://forum.kerbalspaceprogram.com/index.php?/topic/155465-most-112x-near-future-technologies-august-26/) - Adds nuclear reactors. Best paired with [Kerbalism System Heat](https://github.com/judicator/KerbalismSystemHeat) for much better heat management with System Heat.
* [Near Future Exploration](https://forum.kerbalspaceprogram.com/index.php?/topic/155465-most-112x-near-future-technologies-august-26/) - Adds antennas and other probe parts, including some extremely large folding antennas.
* [Near Future Solar](https://forum.kerbalspaceprogram.com/index.php?/topic/155465-most-112x-near-future-technologies-august-26/) - Adds large solar panels, and ROSolar will use its models if it is present.
* [Shuttle Orbiter Construction Kit](https://forum.kerbalspaceprogram.com/index.php?/topic/186023-111-shuttle-orbiter-construction-kit-stockalike-space-shuttle-orbiter-tubes-v116/) - A high quality (but stockalike) Space Shuttle mod from benjee10.
* [Space Shuttle System](https://forum.kerbalspaceprogram.com/index.php?/topic/132975-122-space-shuttle-system-new-release-26012017/), *Requires Manual Install* - A high quality, photorealistic Space Shuttle Mod from DECQ. Outdated, but still works fine on KSP 1.12.3.
* [Buran Energia Mod](https://forum.kerbalspaceprogram.com/index.php?/topic/199703-18-112x-buran-energia-fully-usable-21-rssro-compatible/) - A high quality, photorealistic Buran and Energia mod from DECQ and Alcentar.
* [Soviet Spacecraft](https://forum.kerbalspaceprogram.com/index.php?/topic/133579-18x-112x-soviet-spacecraft-soyuzvostokvoskhodloklkparom-8-26-21/) - Contains most Soviet spacecraft, including Vostok, Voskhod, Soyuz 7k-OK, LOK, and T, and TKS/VA.
* [Salyut Stations](https://forum.kerbalspaceprogram.com/index.php?/topic/79732-18x-112x-salyut-stations-salyutalmaz-8-26-21/) - Contains parts for Soviet Salyut/Almaz stations.
* [Stockalike Station Parts Expansion Redux (SSPX)](https://forum.kerbalspaceprogram.com/index.php?/topic/170211-*) - Adds many high quality customizable station parts beginning with early station modules and proceeding towards greenhouses and centrifuges.

## §5: Quality-of-Life Mods
* [Advanced Fly-By-Wire](https://forum.kerbalspaceprogram.com/topic/175359-112x-afbw-revived-joystick-controller-mod/) - Adds an interface to improve the controller handling of KSP and allows control remapping mid-flight. Useful for gamepad, joystick and HOTAS users.
* [Docking Port Alignment Indicator](https://forum.kerbalspaceprogram.com/index.php?/topic/40423-181-docking-port-alignment-indicator-version-685-updated-121419/) - Adds a camera that gives the relative velocity (forward/back and side-to-side) and angle to a target docking port, making it much easier to dock.
* [Editor Extensions Redux](https://forum.kerbalspaceprogram.com/index.php?/topic/127378-112x-editor-extensions-redux-released-with-selectroot-merge-stripsymmetry-nooffsetlimits/#comment-2314915) - Gives more symmetry options, finer part angle control, and other VAB/SPH quality of life features.
* [Historian Expanded](https://forum.kerbalspaceprogram.com/index.php?/topic/138848-181-historian-expanded/) - Adds an informative and RO-integrated HUD/infobar to your screenshots. Highly configurable.
* [HyperEdit](https://forum.kerbalspaceprogram.com/index.php?/topic/34785-112-hyperedit-v158-july-10-2018-cheat-teleporter-orbitplanet-editor-more/) - Same as stock, good for testing, debugging, and saving yourself from the occasional Kraken attack.
* [Kerbal Alarm Clock](https://forum.kerbalspaceprogram.com/index.php?/topic/22809-112x-kerbal-alarm-clock-v31300-april-10/) - Integrates with several RP-1 features to stop warp on alarms. Almost required for deep-space missions. It may help to download [Stock Alarm Clock Disabler](https://forum.kerbalspaceprogram.com/topic/219015-112x-stock-alarm-clock-disabler/) as well to remove clutter.
* [Kerbal Engineer Redux](https://forum.kerbalspaceprogram.com/topic/17833-130-kerbal-engineer-redux-1130-2017-05-28/) - As of the 1.1.9.5 release, KER is now compatible with RP-1. This mod is similar to MechJeb, but it has smaller UIs that can display useful information, It may slightly misreport delta-V. (needs to be confirmed)
* [Kerbal Wind](https://forum.kerbalspaceprogram.com/topic/195587-1123-kerbal-wind-continued/) - Simulates wind and turbulence, especially useful for realism when flying planes.
* [Kronal Vessel Viewer Continued](https://forum.kerbalspaceprogram.com/index.php?/topic/190989-18x-19x-kronal-vessel-viewer-kvv-011-a-mod-of-a-different-color-02020-mar-14/) - Generates crisp orthorhombic projected images of your rockets. You might have to fiddle with your DirectX settings to get it working right.
* [KSP Resonant Orbit Calculator](https://forum.kerbalspaceprogram.com/topic/177833-112x-ksp-resonant-orbit-calculator/) - An easy calculator to determine how large an orbit needs to be to have continuous line of sight between a certain amount of equidistant satellites. Works on all planets.
* [Lunar Transfer Planner](https://github.com/KSP-RO/LunarTransferPlanner) - Greatly simplifies the process of planning when to launch a mission to the Moon, almost required for Principia.
* [NavHud](https://forum.kerbalspaceprogram.com/index.php?/topic/167039-112x-navhud-renewed/) - Full-screen navball overlay. Helps a lot with lining up planes for a runway landing, making sure your solar panels are orientated correctly, and docking vessels using its included aligning indicator.
* MechJeb Dev - A considerably updated version of MechJeb with new features that is not normally accessible on CKAN as it is still in unstable development. Can be accessed on CKAN by going to "Settings", "CKAN settings", hitting "New" under "Metadata Repositories", hitting "MechJeb2-dev", hitting "Add", and then reloading CKAN and searching for "MechJeb2-dev".
* [Precise Maneuver by Morse](https://forum.kerbalspaceprogram.com/index.php?/topic/207261-*/) - Provides an improved GUI to fiddle with your maneuver nodes.
* [TAC Fuel Balancer](https://forum.kerbalspaceprogram.com/topic/186526-112x-tac-fuel-balancer/) - This mod allows for easy transfer of fuels between fuel tanks, and balancing of fuels between tanks.
* [Time Control](https://forum.kerbalspaceprogram.com/topic/143763-112-time-control-211/) - Similar mechanics to Better Time Warp, but also allows you to pause the physics and use slow-motion.
* [The Janitor's Closet](https://forum.kerbalspaceprogram.com/topic/147463-112x-end-your-parts-list-nightmare-introducing-the-janitors-closet/) - Very useful for hiding parts in the VAB/SPH that you don't want to use anymore.
* [Trajectories](https://forum.kerbalspaceprogram.com/index.php?/topic/162324-131-181) - A useful mod for predicting your landing spot on any celestial body, even accounting for atmospheric drag, lift, and drag. Mostly compatible with Principia.
* Transfer Window Planner Fork - Nazfib's fork of TWP that allows you to compute transfers to other planets from a non-equatorial orbit. Nearly required for interplanetary maneuvers in RSS.
* [Transfer Window Planner 2](https://github.com/Nazfib/TransferWindowPlanner2) - Nazfib's continuation of TWP, more accurate than the original and with an updated UI. Requires Mechjeb 2.15+.
* [VAB Organizer](https://forum.kerbalspaceprogram.com/topic/226604-1125-vab-organizer-rp-1-configs-v103/) - with the [RP-1 Configs](https://forum.kerbalspaceprogram.com/topic/226604-1125-vab-organizer-rp-1-configs-v101-the-solid-update/). Adds Subcategory headers within the VAB part list (for ex. Engine types, Country of origin, Tank type)
* [Waypoint Manager](https://forum.kerbalspaceprogram.com/index.php?/topic/194876-112x-waypoint-manager-new-dependency-added/) - Display waypoints in flight and create custom waypoints. Essential for making targeted landings on other bodies and on Earth.
* [WASD Editor Camera Continued](https://forum.kerbalspaceprogram.com/index.php?/topic/121386-112x-wasd-editor-camera-continued-new-dependencies/#comment-2190864) - A very different way to move around in the VAB and SPH, but can make crafting large and complex crafts much easier.
* [Wernher Checklist Continued](https://forum.kerbalspaceprogram.com/index.php?/topic/157192-112x-werner-checker-continued-customizable-editor-pre-flight-checklist/) - Adds a checklist to the VAB that detects if certain parts (solar panels, RCS, parachutes, payload, etc.) are on your vessel before you launch and also adds a pre-flight checklist that you can access while on the pad and in flight. Helps to prevent a mistake from becoming a scrub and having to roll back to the VAB.

### External Tools
* [KMAT](https://github.com/Zange10/KMAT) - A fairly new C-based gravity assist calculator.
* [KSP MGA Planner](https://nmisyats.github.io/KSP-MGA-Planner/) - Online gravity assist calculator, can be slow.
* [KSPTOT](https://github.com/Arrowstar/ksptot) - Very competent (but large and decently slow) gravity assist calculator, along with other mission planning aspects.
* [orbital-math.com](https://orbital-math.com/) - Formerly rocketreference.com, this website hosted by Pap1723, a developer of RP-1, contains several calculators for various orbital formulas and scenarios.

## §6: The Blacklist: Mods to Avoid
The following is a list of mods, which, despite being commonly recommended for use with RSS/RO/RP-1 (even by CKAN), you may not want to install after all.

* Actual Sites: Airports - A very cool mod that adds 600 runways across the entirety of Earth. Unfortunately, it consistently causes [extreme lag](https://discord.com/channels/319857228905447436/512556137380315139/1424314865857597443) [in the SPH](https://discord.com/channels/319857228905447436/512556137380315139/1508711153298051144) for unknown reasons. The runways also lack a KSC, so they are lacking in some RP-1 features compared to the KSC's runway of wherever your KSC is located.
* BDB - Seems to cause numerous B9PartSwitch errors when installed. The various RO mods contain many BDB models with their own custom configs, so you're only missing out on a few parts anyway.
* SCANsat - SCANsat v20.x consumes an extreme amount of memory when used with RSS (Often in excess of 32 GB). If you are using SCANsat, you should disable visual maps by going to the Gamedata/SCANsat/PluginData/Settings.cfg and setting `VisibleMapsActive` to `false`, which will help reduce memory usage. *May no longer be true after SCANsat [v22](https://github.com/KSPModStewards/SCANsat/releases/tag/v22.0), more testing needed.*
* Shadow Space Technologies Unlimited (SSTU) - Under no circumstances should you consider using SSTU. It simply doesn't work nor will it ever with RP-1. ROTanks provides some of the functionality you're looking for.
* Flight Manager for Reusable Stages (FMRS)/Booster Guidance - Throws off game balance in RP-1, as it was not achievable IRL until the 80s with Shuttle. Fine to use in RO.
* Stage Recovery - Throws off game balance like FMRS, but also spams your log and adds lag. Don't use it.
* Textures Unlimited Recolor Depot (TURD) - Basically useless in RP-1, as you will use mostly Ven's or SXT parts, which this mod doesn't touch. Completely useless if you are using ReStock. Not a hard blacklisting, but generally not worth the extra load times.
* KRASH - simulations are now handled by RP-1.
* Rocket Sound Enhancement - Not configured for RO, and will fight with ROWaterfall resulting in MM errors.
* Engine Lighting Relit - Not configured for RO, and spams the log with error messages.
* Deadly Reentry - Not needed and may break game physics.

## §7: Unlisted Mods
These folders and files contain the configs for nearly every mod that has compatible configs with RO and/or RP-1. These lists should only be used when you want to check if a mod you are considering has (some) compatibility, not as a list for adding new mods to your save, as many of these mods only have a few parts configured.

### RO

Note: Just because a mod has configurations with RO, it does not mean it has configurations with RP-1.

[RO Dependent Mods](https://github.com/KSP-RO/RealismOverhaul/tree/master/GameData/RealismOverhaul/RO_DependentMods)

[RO Recommended Mods](https://github.com/KSP-RO/RealismOverhaul/tree/master/GameData/RealismOverhaul/RO_RecommendedMods)

[RO Suggested Mods](https://github.com/KSP-RO/RealismOverhaul/tree/master/GameData/RealismOverhaul/RO_SuggestedMods)

### RP-1

Note: Just because a mod has configurations with RP-1, it does not mean it has configurations with RO.

[Tech Tree Part Browser Data](https://github.com/KSP-RO/RP-1/tree/master/Source/Tech%20Tree/Parts%20Browser/data)

[RP-1 Tree Engines](https://github.com/KSP-RO/RP-1/blob/master/GameData/RP-1/Tree/TREE-Engines.cfg)

[RP-1 Tree Parts](https://github.com/KSP-RO/RP-1/blob/master/GameData/RP-1/Tree/TREE-Parts.cfg)

[RP-1 Tech SubConfigs](https://github.com/KSP-RO/RP-1/blob/master/GameData/RP-1/Tree/TREE-SubConfigs.cfg)