## Introduction
This tutorial will get you up and running in RP-0. We'll cover a couple of the easily-missed bits during installation, then dive right into gameplay. At the end of this tutorial you should have breached the Earth's atmosphere and have enough science to unlock the Early Orbital Rocketry node.

## Installation
We suggest you install RP-0 via the CKAN.
* Texture pack: Unless you are running KSP on Linux x64, you will not be able to use the 8192 DDS texture pack for RSS. Get the 4096 or 2048 DDS pack instead. However, you can manually download the 8192 DDS pack and swap in, say, the Earth textures from it--that should work.
* Recommended mods: Please download all the mods that RO and RP-0 recommend (it's a tab on CKAN). That will get you the full experience. *Note that some of the recommended mods make things harder. Check [here](http://forum.kerbalspaceprogram.com/threads/99966) for more info, and make sure you are ok with the changes they make before installing them!*
* Procedural Parts: Make sure you get Procedural Fairings, Procedural Parts, and a procedural wings mod (either Procedural Wings or B9 Procedural Parts [preferred] ).
* Info mods: It's highly recommended you grab either MechJeb or KER; you'll want some way to show delta V values. RCS Build Aid is also very useful.
* Part packs: Note, however, that RP-0 doesn't support all the part packs that Realism Overhaul does. FASA is decently well supported and if you want more than RP-0's base parts you can install that too.
* Extra bits: *Note that the RSS RemoteTech config may not be selected by default.* Make sure you add it or you will not have all the ground control stations you should.
* RAM issues: Since RP-0 doesn't need that many part packs, your RAM issues will be lighter than with a full RO install. However, if you're on Windows we highly recommend running KSP in OpenGL mode (you will also need to run it in windowed mode, although KSP does support borderless windowed mode that looks the same as full screen). With OpenGL mode, you will be safe using the 4096 pack, perhaps even with some 8192s. OS X has a lower RAM limit and thus you must be more careful, and Linux has x64 support so you needn't worry at all. However, note that **if you run OpenGL mode on Windows, or Linux x64, you don't need Active Texture Management** though converting all your part textures to DDS will lower load times considerably (you can do that with an independent tool, you don't need ATM to do it).
* Building limits: KSP's space center building-based limits are hardcoded. If you want designed-for-RP-0 limits, you'll need to download [this file](https://www.dropbox.com/s/rvf0nu0kexzq0gi/Assembly-CSharp.dll?dl=0) and replace your existing file (it'll be in KSP/KSP_Data/Managed).
* Depending on how you installed RP-0 and RSS, you may need to install "SmokeScreen" to be able to see flames and smoke.

## Starting
Now it's time to start playing RP-0! Note that if Active Texture Management is installed, first start will take a very long time. Even if it's not, however, Module Manager will take a while to build its patch cache. Go make a cup of tea or something. When you return, and KSP finishes loading, you should see a "Real Solar System done" dialog and the planet in the background will be Earth. Close the dialog and click Start. Now choose to start a new game, pick your name and title, and then select Moderate difficulty. Click to start the game and away you go!

## At The Cape
You find yourself at what looks like Cape Caneveral in the early evening of December 31st, 1950; it's January 1st 1951 over in Greenwich, England. The first thing you're going to want to do is dismiss the tip window. Now you need to deal with the settings windows: Choose Enable, then Community Tech Tree in the Treeloader window; click close on the TAC Life Support window (accepting defaults), and click ok on the Kerbal Construction Time window (accepting defaults).

![](https://i.imgur.com/JWWdali.png)

The Space Center that greeted you, however, isn't *actually* the Cape; we're going to need to tell KSP that we want to be building and launching our rockets there. Head on over to the Tracking Center. You'll see Earth, with rocket icons sprinkled around. These are the various launch sites you can pick from. Spin the globe east until you find the icon labeled "US - Cape Canaveral":

![](https://i.imgur.com/Shmvh5N.png)

Click it:

![](https://i.imgur.com/MKOvW6r.png)

Welcome to Cape Canaveral!

Next we'll apply our first upgrades in KCT. Click the KCT icon on the upper right, and choose the spend points option. Sink all your points into the first VAB rate.

![](https://i.imgur.com/unEHszI.png)

Your upgrade window should look something like this now:

![](https://i.imgur.com/r2mjZZa.png)

## Mission 1
Now it's time to go to Mission Control and grab yourself some contracts, so click to enter the Mission Control building. If it's hard to see, don't be afraid to warp until morning; you have plenty of time. Once you enter Mission Control, you'll see a bunch of contracts. While you can also start a flight-based career in RP-0, this tutorial will assume you'll be flying rockets, so we'll leave aside the "5000m Altitude Record" contract--that one requires a crewed vessel (say, a Beech Bonanza). Instead, select the 'Launch a New Vessel" contract and the "Sounding Rocket Record" contract. Now exit the building.

## My First Rocket
Enter the VAB, let's build our first sounding rocket! Dismiss the tip and then look to the left; you'll note that a fair few parts are marked "Non-RP0." This means that they are not properly placed or costed by RP-0. Some parts say "RP0 nocost"; these are parts in the correct tech node but don't have correct cost. If you want the full RP-0 experience, please don't use those parts.
We're going to build a small sounding rocket. The first thing to note about this rocket is that it will be unguided. You'll be able to stage (and shut off the engine if you wish) but you won't be able to make it pitch, yaw, or roll. For that reason, you'll need a very high off-the-pad thrust to weight ratio, but happily such a thing is very possible. There will be a warning dialog in the VAB throughout construction letting you know that the rocket is uncontrollable (it'll say insufficient avionics mass, but you don't have any parts unlocked that will increase avionics mass--the sounding rocket avionics core will never allow control).

Building the rocket:
* Give your vessel a name.
* Put down a sounding rocket avionics package
* Attach a procedural fairing base to its top and resize the base to 0.3m
* Attach the thermometer and barometer to the top of the base, balancing each other.
![](https://i.imgur.com/8AnmRTN.png)
* Go to Action Group mode and add action groups for the "Perform experiment" option on the two instruments and your avionics core. If you don't have Action Group mode unlocked, see the Installation section.
![](https://i.imgur.com/LPpAZS8.png)
* Now attach some fuselage fairing sides to the fairing base. Note that there are two types of fairings: "regular" fairings, which can be jettisoned; and fuselage fairings, which are a permanent part of the rocket and cannot be jettisoned. Regular fairings are located in the Aerodynamics tab, and fuselage fairings are located in the Structural tab. Notice the lack of staging icons for the fuselage fairings.
![](https://i.imgur.com/UuxdCVN.png)
* The nose section is completed; now add a procedural tank and place it under the avionics core. Make it, too, 0.3m wide, but relatively long (~1.25m). Change the type from Structural to Fuselage. Don't worry about the 86% utilization; for this type of tank, it's the approximate amount of the cylinder volume that's actually used by the capsule tank(s) inside.
* Attach an Aerobee Sustainer engine to the bottom of the tank, then right-click the tank and choose to autofill it with propellants for the engine (IRFNA and Aniline).
![](https://i.imgur.com/U8tuTp7.png)
* Now add some fins to the base of the rocket, if you're using B9 proc wings you can't quite make them small enough, but they'll serve.
![](https://i.imgur.com/0TJD4lD.png)
* Examine your TWR. If it's less than ~2.75 at sea level (MechJeb->Delta V stats window, click All Stats, SLT column; KER->atmospheric mode, min TWR) then shorten your procedural tank. The high SLT is needed here so the rocket can quickly reach a speed where the fins can stabilize the rocket.
![](https://i.imgur.com/yMCVpD7.png)
* Now go to rotate mode, then click on the avionics core. Turn off angle snap, then click the blue ring and tilt the rocket *slightly* towards the opening of the VAB. This gives the rocket a slight eastward lean, to let it cover some distance (and to try to keep it away from the rest of the KSC in case something goes wrong). 
![](https://i.imgur.com/Dxv93i2.gif)
* Add a launch clamp. That's your last part. Right-click on the clamp, and click "Enable Pump" to keep your rocket topped off until launches (it's not a problem now, but later when you start using cryogenic fuels some fuel will boil off before you launch; the pumps in the clamps keep everything topped off).
![](https://i.imgur.com/uUZHKo0.png)
* Finally, check out the staging list on the lower right. You want your engine only in the first stage, then the launch clamp, then the fairing base and sides (if you didn't use fuselage fairings) at the top. Firing the engines before releasing the rocket makes sure that the engine ignites properly, and helps get through the initial firing period where engines have a higher failure rate. You don't need to worry about consuming fuel because the pump keeps the tank topped off. If your engine fails to ignite (use the F3 log to check), you can right-click the engine and manually activate it.

With the rocket done, click the "Save" button, then the "Launch" button. If you have KCT installed (as you should) it will bring up a dialog. Choose to build the rocket, then exit the VAB, otherwise skip to Go For Launch. Now, click the KCT icon and it will show you a list of building vessels; click the warp-to button to warp to completion of the rocket. Once it's done, click the rollout button, then warp to completion of rollout. Finally, click the Launch button next to the vessel.

## Go for Launch!
With your bird on the pad, it's time for launch! Once everything stabilizes, hit space (or whatever you bound stage to) and off you go. Make sure to do all your experiments once you're flying, and choose to transmit them all (pure-data experiments have no transmission penalty, and all experiments return full value the first time--no more grind). Note that there is no data from experiments done on Earth's surface, so don't expect to get anything from before launch (or later when landed or splashed, for recoverable vessels).
Once you reach the altitude record altitude, hit "x" (or whatever you bound cut throttle to) to shut off your engine. Altitude records keep getting higher, so you'll want to use another launch to reach the next record. Now watch as your rocket makes a gentle arc and then impacts the ground (or the water, if you're far enough out).

## We've Got A Problem
Due to TestFlight, engine reliability is simulated. The Aerobee sustainer is a very early and finicky engine, and for that reason it might cut out before you even reach your desired altitude. If it does, go back to the VAB and load your vessel, then either choose to build it again (and repeat the steps) or launch it directly (no KCT). The more you launch, the more data you build up and the more reliable your engine becomes.

## Higher, Faster
Once you complete your altitude record, go back to Mission Control and select another, higher, sounding rocket record. Repeat the Go For Launch process again, noting that you won't be able to get science again until you hit 50 kilometers apogee. Once you start being unable to reach the record, it's time to build a full-on sounding rocket, i.e. a booster and a lower-TWR sustainer. We're going to model it off the WAC Corporal / Aerobee (just as our one-stage one was modeled off a shorter version of the WAC sustainer).

## Building the WAC
Go to the VAB and load your sounding rocket. We're going to lengthen it and add a kick stage.
The steps:
* Detach the launch clamp
* Click the avionics core to pick it up, then hit space. That will reset orientation.
* Extend the procedural tank until the sea level TWR of the rocket is down to 2.0. If the fins don't stay at the bottom of the tank, move them down.
* From the structural tab, grab a procedural decoupler and place it under the engine. Resize it to 0.3m
* From the engines tab, grab the Tiny Tim kick stage, and place that under the decoupler.
* Click the buttons in the lower left to show Center of Mass and Center of Pressure (KSP calls the latter "center of lift").
* Now add some fins to the Tiny Tim stage, making sure that they are large enough to have the blue CoL icon below the yellow/black CoM icon.
* Finally rotate the whole craft again, then add the clamp back, and lastly reconfigure staging. The clamp and the solid booster should be in the first stage (from the bottom), the engine and the procedural decoupler should be in the second, and then the procedural fairing base decoupler and the fairing sides should be in the highest stage.

Save the vessel under a new name, then go through the above process to get it to the pad.

## Go for Launch 2.0
With this sounding rocket, you should easily be able to clear 60km, and perhaps get rather higher. The launch procedure is slightly more complicated: first stage to light the booster (and detach the clamp), then *immediately* stage to decouple the now-spent booster and light the sustainer (the booster only burns for 0.6 seconds). Then ride the rocket up, remembering to do a new set of experiments once you get over 50km in altitude.

With a rocket this powerful, you can also tilt it right (in the VAB) rather more than 5 degrees, and try to get water biome science. Note that due to KSP limitations, KSP won't realize you're over water until you're about 20km out to sea. Try launching at about a 40 degree tilt, that should be enough to get you out over the water.

## Slipping the Surly Bonds of Earth('s atmosphere)
Once you reach 100km or so, it's time to try to exit the atmosphere. At the Mission Control building, accept the "Escape the atmosphere" contract. Now go to the VAB and stretch your upper stage even more, such that your sea level TWR is no more than 1.5. That should be plenty to blow past 130km and reach space.

Once you've reached space, remember to run all your experiments again. You should now have enough science to unlock the Early Orbital Rocketry node. Exit back to the space center once you successfully transmit that science.

## Moving On
Back at the space center, go to the R&D building and click on the Early Orbital Rocketry node. You should have enough science to unlock it now; if for some reason you do not, try launching your large sounding rocket out over the sea, you should be able to get Flying High science with it. If that's still not enough, you'll need to stretch the upper stage even more and then try to get Space Low science from over the water.

At any rate, with the Early Orbital Rocketry node selected, you can click to unlock it. Once you do, you can exit the R&D screen and go back to the space center. Now, you need to wait for your scientists to finish researching the technology. You can either launch some more sounding rockets in the mean time (say, trying for Space Low over the water), or warp straight to completion. Either way you'll need to warp, because it will take a long time to unlock that node (6 years if you put no points into science unlock rate and all points into VAB build rate, as this tutorial suggested). Click the KCT button, go to the science tab, and warp to completion. Now you're ready for the next step, reaching orbit!