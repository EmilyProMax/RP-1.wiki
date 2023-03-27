If you haven't seen it already, you should probably start with the [[New FAQ|New FAQs]]

[RP-0 Kerbal Forum Thread](http://forum.kerbalspaceprogram.com/index.php?/topic/162117-122-realistic-progression-zero-rp-0-lightweight-realismoverhaul-career-v054-june-15/)

## How does the training program for Kerbals work? 
Great question! - I don't know really. Looks like you have to train your Kerbals for Mercury capsules, also for Otter adn conic, but not for Ke111. They have to run a proficiency course first and then a mission course. Otherwise, you cannot select them in the launch menu. 

**Can someone(tm) please fill in here?** - More info on https://github.com/KSP-RO/RealismOverhaul/wiki/RP-1-New-Features-for-v1.0) 


## What would you recommend as a first launch?

Great question! We have a [Getting Started Tutorial](https://github.com/KSP-RO/RP-0/wiki/RP-1-v1.1-Tutorial-Early-Career-%5Bnow-with-First-Sounding-Rocket-walkthrough%5D) that can help you get flying in no time.

## How do I rescale my parachutes?

Go to the action groups screen, select the parachute, and choose "next/prev size".

## Why is it so dark?

Because it's night, and the sun is occluded by Earth. Either warp forward ~8 hrs, or launch something into orbit to get to the sunny side.

## I'm on the launchpad, but my electric charge goes down. How do I fix this?

Use a launch clamp. It'll keep your charge fresh until launch.

## What is this red message in some contracts.

![destroy](https://cdn.discordapp.com/attachments/329685702247841792/538868422487048193/unknown.png)

Some payloads are removed from play after completing the contract because it would be used not by the agency but by the paying customer. 

## How do I get those sweet interstages like NathanKell?

1. Build stage
2. Select "interstage fairing adapter" or whatever it's called (next to the other fairing bases)
3. Place its floating node on the node you want to decouple from (the bottom of your engine or, if a cluster, the bottom of the tank)
4. Right-click the base and tweak as desired. Set top diameter to the diameter of your stage, set base diameter to the diameter of the stage you will be building below, set height as desired. If attached to the bottom of the engine, set extra height so the engine is covered
5. Add fairing sides
6. Move the staging order as desired, noting that if you're not using KJR the decoupler built into the base does nothing, the thing will only decouple when all fairings have.

Note that it's the *fairings themselves* which are holding the upper stage in place. When you decouple them, the joints disappear, and everything separates as intended.

## My antenna says it has a range of 200km but I can connect farther than that! Why?
RP-0 uses the so-called "root model" for antenna ranges. Basically, an excellent transmitter/receiver on one end (like, a ground station) can connect to a puny radio over a distance that vastly exceeds the small radio's nominal range. The Remotetech wiki has a brief paragraph (https://remotetechnologiesgroup.github.io/RemoteTech/guide/settings/#alternative-rules).

RO includes a lot of groundstations for Earth, with varying ranges. Check GameData/RealSolarSystem/RemoteTech_Settings.cfg for details; for (almost) all practical purposes, the number that matters most is that the "big three" Deep Space Network stations in Goldstone, Madrid and Canberra each have the tremeduous range of 1.14e14 meters.

The three DSN stations are placed in such a fashion that once you're more than 10-20,000km from Earth and anywhere between +-55° of Earth's equator (or anywhere near the ecliptic), you will always be in view of at least one of them. This is not an accident.

Rules of Thumb:

* You can assume that every omnidirectional antenna will have 100x it's nominal range when trying to connect to earth. In other words: The Sputnik whip antenna is good for geostationary, and the Communotron-16 (the stock starting antenna) can talk back to earth from the moon. If you lose connection during ascent or in low earth orbit, it's usually not due to a lack of antenna range, but because all ground stations are behind the horizon. 

* Two equal antennae will have their ranges doubled when talking to each other, that is, two Communotron-16 can still talk to each other from 8Mm apart. They are entirely suitable to build an early comm network.


The actual calculation:

1. Determine the ranges of the two nodes. If they are communicating by dish, that's merely the maximum dish ranges of the two nodes. If a node is using omni antennae, however, the range is the sum of the omni ranges (so 4x 4,000km omnis = 16,000km).
2. Determine which of the two nodes has a smaller range.
3. The range between the nodes now is: (the smaller range) + SQRT(range1 * range2), capped at a maximum of 100x the smaller omni range, or 1000x the smaller dish range.


For example, a 200km sounding rocket core can talk to a 75,000km ground station (all launch sites and MSTN sites) at a maximum range of:

Min(200 ; 75,000) + Sqrt(200 x 75,000) which becomes

200 + Sqrt(15,000,000)) which becomes

200 + 3,873

So talking to that ground station, it has a maximum range of 4,073km.

However, RO also includes three Deep Space Network stations, with ranges of 114,000,000,000km. The comm range between a DSN station and a 200km probe core is 20,000km: the formula resolves to a much larger number, but omnis are limited to 100x their nominal range (actually, the DSN so far overpowers all omnis in the game that you can always assume the 100x value for omnis *when talking to earth* -- communication between vessels is another matter, of course).

## Why can't my Kerbal plant a flag when our Astronaut Complex is level 2 and clearly says "Kerbals can place Flags"?

Due to a stock bug RP-0 doesn't allow this until level 3.  Sorry kids.

## How do I hide all non-RO/RP0 parts?

Create a folder in GameData called NoNonRp0.  Delete your GameData/ModuleManager.ConfigCache file and then restart KSP.  There are hooks in the RP0 ModuleManager config that will see that directory and assign the parts to an invalid node in the tech tree.  See the code [here](https://github.com/KSP-RO/RP-0/blob/2c6d0c75dc3a7bae297ca6d956b1a183b2ca9f25/GameData/RP-0/NonRP0.cfg#L34-L35)

Note that this will still load the parts, but they will be inaccessible via the tech tree and removed from the editor menu.

## How can I add costs for New Parts?
You will have to use the JSON files or the Parts Browser which is detailed in a different post. See the sidebar for the link.

TLDR: There are no specific rules, come up with good pricing, placement and reasons, and be prepared to defend those reasons and sometimes admit they might be too far fetched and have at it!

There is not a consensus on how things should be. However, my opinion (and others may disagree), is that mostly everything after Apollo can be adjusted based on gameplay and alternate possibilities.

We still want things to have realism as the core focus. So while it "might" have been possible to have a Mars mission in 1975, it is incredibly unlikely and something in the 80's makes a lot more sense. If the US decided not to pursue the Shuttle, things would have been very different. A lot of what has been looked at is based on the FANTASTIC alternate history Eyes Turned Skyward: https://www.alternatehistory.com/wiki/doku.php?id=timelines:eyes_turned_skyward_spacecraft_and_launch_vehicle_technical_data

This is a very plausible way of how things could have happened in an alternate reality. These are the types of decisions and setups that we not only encourage, but love. If you can come up with the reasons why you have chosen to put specific parts in nodes and come up with sensible costs based on what has come before, what could have happened, and what came afterwards, it would be fantastic.

RP-1 is a great mod, right up until you land people on the Moon. Then you can build a large space station, but it is rather linear in how things were done historically. Some stuff like Real ISRU attempt to bridge some of that gap, but there are not a lot of options. If you could develop some alternate reasons for parts to be put into an interesting place during the time frame of like 1975 to 2000, it would be phenomenal.