## Mod installation:
- install KSP 1.3.1
- [Install CKAN](https://github.com/KSP-CKAN/CKAN/releases), point it at the ksp1.3.1 install
- install rp1 and its dependencies via ckan

![](https://cdn.discordapp.com/attachments/329685702247841792/546330328747212820/unknown.png)

- tell ckan to accept 1.3.0-specifc mods. select b9-procwings-fork, NOT b9-procwings-modified

![](https://cdn.discordapp.com/attachments/319857228905447436/535630692101652504/unknown.png)

![](https://cdn.discordapp.com/attachments/319857228905447436/535630334897946634/unknown.png)

- override ckan's Advanced Jet Engines version with v2.10.0, last 1.3.1-compatible version (bad metadata causes a 1.4.x version to get used)

![](https://cdn.discordapp.com/attachments/319857228905447436/535632152826609665/unknown.png)

- if you want RSSVE, do NOT install it via ckan. [Follow its installation instructions](https://github.com/PhineasFreak/RSSVE/wiki/Installation)
- Proc Fairings For Everything isn't on ckan, [install from github](https://github.com/KSP-RO/ProceduralFairings-ForEverything/releases/tag/v0.2.0)
- Kerbal Renamer isn't on ckan, [install from github](https://github.com/KSP-RO/KerbalRenamer/releases/tag/0.8)

### TBD:
- contract configurator might need [a non-CKAN backport](https://github.com/KvaNTy/ContractConfigurator-Backports/releases/tag/1.25.0-BP1.3.1) for best results; investigation is ongoing
- and this might depend on [a particular remotetech version](https://github.com/RemoteTechnologiesGroup/RemoteTech/releases/tag/1.8.13.131)

## KRASH Config
RP-1's KRASH preset [isn't installed automatically](https://github.com/KSP-RO/RP-0/issues/936).
Copy the RP-0 settings group of [the cfg](https://github.com/KSP-RO/RP-0/blob/44ad20864f83f8263092d7ce20f8510d8bc47784/GameData/RP-0/KRASH_Settings.cfg#L1) and add it to `GameData/KRASH/PluginData/KRASHCustom.cfg`.
In-game, open Krash's UI to select the preset.

## Module Manager Backports
[ModuleManager-RO](https://ksp.sarbian.com/jenkins/job/ModuleManager-RO/lastSuccessfulBuild/artifact/ModuleManager-4.0.1.zip)

## Real Fuels Backports
[See 1.3.1](https://github.com/NathanKell/ModularFuelSystem/releases), requires [MechJeb #855 or newer](https://github.com/lamont-granquist/PrimerVectorMechJeb/releases/tag/858-132) for ullage to work properly

[MJ PVG 859-132](https://github.com/lamont-granquist/PrimerVectorMechJeb/releases/tag/859-132)


## Backports and Masters NEEDED for MASTER RP1 AS OF 2/2/2019

[Custom Barn Kit - Backport to 1.3.1](https://ksp.sarbian.com/jenkins/job/CustomBarnKit-RO/lastSuccessfulBuild/artifact/CustomBarnKit-RO-1.1.19.0.zip)

and

https://github.com/KSP-RO/KCT

## Master or  Beta Release mods with fixes or features likely for next release

Polygon parts added to proc tanks and better handling of Textures. May Break saves.
![Proc tanks Polygons](https://github.com/MikeOnTea/ProceduralParts/releases/tag/polygonBeta2)

Test flight master has additional information and tuning
![Test FLight MASTER](https://github.com/KSP-RO/TestFlight)

## CUSTOM SETTINGS IN MENU

Also if you don't want to play with Retirements and or Training reduce your payouts a bit and see the difficulty options in game [ESC]--->

![RP0 Diff options](https://cdn.discordapp.com/attachments/329685702247841792/538731359523569666/unknown.png)