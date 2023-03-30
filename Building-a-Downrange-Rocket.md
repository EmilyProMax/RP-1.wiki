# Introduction

A downrange rocket is a sub-orbital rocket that can potentially complete either the Downrange Distance LV Development, Low Space Film Return, or Advanced Biological Suborbital Experiment contracts. It is much larger and more expensive than a sounding rocket, so never build a downrange rocket for a contract that a sounding rocket can complete.

## Contents

* 1: [Basic Design](#1-basic-design)
* 2: [Engine and Fairing](#2-engine-and-fairing)
* 3: [Near Earth Avionics](#3-near-earth-avionics)
* 4: [Fins with an Engine Fairing](#4-fins-with-an-engine-fairing)
* 5: [Dry Center of Mass and RCS Build Aid](#5-dry-center-of-mass-and-rcs-build-aid)
* 6: [Flying a Downrange Rocket With Mechjeb](#6-flying-a-downrange-rocket-with-mechjeb)
* 7: [Diagnosing the Flight](#7-diagnosing-the-flight)
* 8: [Buying KCT Points](#8-buying-kct-points)
* 9: [What Comes Next](#9-what-comes-next)

## 1: Basic Design

Like we did with the sounding rocket, lets look for a real life example to inspire our downrange rocket. Testing was done on captured V-2 rockets, so that makes an excellent design to mirror. The general shape and components of a V-2 is not unlike an Aerobee, just bigger in scale.

![](https://upload.wikimedia.org/wikipedia/commons/7/79/Esquema_de_la_V-2.jpg)

* **Avionics:** In the tip of the rocket. They include the flight control electronics, batteries, experiments, and an antenna. However unlike the Aerobee, a V-2 can gimbal and steer itself using **near-earth** avionics, which are much larger than a science core. Note that the V-2 has something _special_ that the Aerobee doesn't: a **warhead.** RP-1 is peaceful so we have no use for explosives, but it's important to remember that a 1000kg warhead _was there_ when analyzing the rocket's stability.

* **Fuel tank:** The middle of the rocket.

* **Engine, boat tail fairing, and fins:** The bottom of the rocket. The V-2 engine is **much** larger than the Aerobee's, so it looks kind of ugly "naked." You can make it streamlined with a boat tail fairing. This is optional; there's slight aerodynamic benefits, but mainly it looks nice. The V-2 has 4 fins "attached" to the fairing. Fins are best placed as close to the bottom of the rocket as you can get them. Without the fairing the fins will "hover" over the engine, which looks weird. If we mount the fins near the bottom of the tank, but above the engine, they won't be hovering anymore, but will be too high up on the rocket, and it will be unstable.

Overall, the process is fairly similar to when we built the Aerobee, except now we're building an engine fairing. Let's go to the VAB! This is a new rocket design, so let's start a new craft file. Start with the procedural avionics part, but don't worry about configuring it for now. Put a conventional fuel tank underneath. In the payload tab, find the boat-tail adapter, press S twice to flip it upside down, then attach it to the fuel tank. We need it upside down because the engine fairing is pointed down, not up.

You have a choice between the A-4 and the RD-100 engines. They're similar, so choose what you like. If you're doing an American play through, pick the A-4. If you're doing Soviet or otherwise don't care, the RD-100 is probably the better choice. Attach your choice on the node directly next to the fairing base (not the floating node.)

I've colored the components again to make them easier to differentiate, but you can feel free to style it however you wish. You should have something like this:

![](https://i.imgur.com/tFI1ac1.png)

## 2: Engine and Fairing

Now that we have the basic components, let's build upwards. Click through the engine's windows to figure out what it needs to operate:

* **Ullage** This engine is subject to the movement of fuel within the tank.
* **Ignitions Remaining: Ground Support Clamps** This engine only has one ignition, and it must be lit on the ground, attached to a launch clamp.
* **Min Throttle: 100** % This engine can only operate at 100% throttle.
* **Rated Burn Time: 70s** This engine is rated for 70 seconds of burn time. It can go longer, but with increasing risk of failure.

The big differences compared to the Aerobee is that it **does not** require HP tanks, and that it **MUST** ignite from a launch clamp.

Now that we know that, let's cover the engine in a fairing. Set the fairing nodes to 2, set symmetry count to 1, pick a procedural fairing, flip it upside down (remember we flipped the boat-tail base,) then attach it. This should put a fairing only on one side, allowing us to more easily see what we are doing.

![](https://i.imgur.com/Q0JP95Z.png)

While still in the boat-tail base PAW, adjust the length to get it near the bottom of the engine. I used 2.9m. Then adjust "top" to narrow the bottom of the fairing (it's upside down remember.) I set it to 0.9m. Adjust the size of the base for a snug fit with the engine. I went with 1.5m. You should have 1/2 of a nice, smooth fairing now!

Make sure "disable crossfeed" is **NOT** clicked. Fuel needs to flow through this part to make it to the engine.

![](https://i.imgur.com/iOnsioI.png)

When you're happy, take the fairing off the base plate, set symmetry to 2, then put it back on. It should smoothly cover the engine. Now open the PAW for the fairing. Disable "Fairing Decoupler." It's cheaper and lighter when it doesn't decouple, and after all, this doesn't need to decouple, so why make it that way?

You can select "toggle open/closed" to open the fairings to get access to the engine and fairing base. It will be closed during flight. At the bottom of the PAW you can select the different styles, and if using the recolorable fairings, you can open the recolor GUI and style them as you like. I made mine orange for visibility and to separate it from the fuel tank, but color yours as you like. 

![](https://i.imgur.com/DflVUHG.png)

Now that we know the width of the fairing, we know how big to make the fuel tank. Match it in size (mine is 1.5m.) Make sure you're not using HP tanks. Highly Pressurized should say "false." Make sure utilization is maxed. For this style of tank it is 83%. Now add the fuel. If the button isn't there, open the fairings with the "toggle open/closed" button, unhook and reattach the engine, and the fuel button should reappear. Now we need to lengthen the tank to get the full burn time of the engine. This engine has a burn time of 70s, plus the 5 free seconds, so we need at least 75 seconds. There's no solid underneath, so we don't need to add any extra time for that, but a little extra won't hurt! I set my tank to a length of 6.4m, which gets 76.2s of burn time.

![](https://i.imgur.com/OMpzl4Z.png)

## 3: Near Earth Avionics

* **Shape:** Like the Aerobee, this will function as our nose cone, so let's make it nose cone-shaped. Select "smooth cone," set the top to 0 and the bottom to 1.5m. How long to make it is up to you. The V-2 is a much more powerful rocket, and isn't as sensitive to optimization like the Aerobee is, so we don't need a nose that is 5 times longer than it is wide. Plus, it would be a lot of empty space we really don't need. How about 3 times? That means a nose that is 4.5m long.

* **Controllable Mass:** Open up the avionics config window if it's not already open. Set the avionics to "near earth." Near earth avionics differ in that you need to select a controllable mass. Controlling more mass requires heavier avionics, but the heavier it gets, the more efficiently it controls compared to it's own mass. Deciding how much to control is an important decision.

You might think the best thing to do is set the controllable mass to the mass of the rocket... and that is certainly ideal... for this rocket. But what about other downrange rockets? They won't be identical to this one. Avionics (especially near earth/deep space) are very expensive. You don't want to tool this any more than you have to. If we set controllable mass to the maximum of the launch pad (20t,) then we know that no matter what rockets we design in the future, the avionics we tool here will work for them as well.

There is a mass/cost penalty to having more avionics control than you need, but not as much as you might expect. 15t avionics are 392kg, and this rocket's ΔV is 3379 m/s. With 20t avionics it's 435kg and the ΔV is 3352 m/s. A small price to pay if it means we only have to tool these avionics once! Thus it is recommended to set the controllable mass of this rocket to 20t.

* **EC:** Near earth avionics uses a lot more EC than a science core, so 400 is a healthy amount. Additional tank volume doesn't matter since we already have a nose cone shape, so select apply (preserve dimensions.)

* **Sounding Payload:** If you look in the PAW you can see some info on our avionics, such as the utilization of 19%, meaning we have the rest of the space for payload. My contract requires 315 units (liters,) and yours might be slightly different. Under "real fuels" click the Tank UI button. This opens up the window to manually add any resources you like. At the top it will say info about how much volume is left for resources. My tank has 536 liters available. Scroll down to the bottom and find "SoundingPayload." Click add. It will default to the maximum available space. Manually type in what your contract requires and click update. The payload should now appear as a resource in the avionics. You can click the Tank UI button again to make the window close.

If the avionics doesn't have enough space, an alternate way of loading sounding payload in the rocket is the use of a thin **HP** tank between the avionics and fuel tank. Using an HP tank for sounding payload is superior in mass and cost to avionics, which contain an expensive service module. For the purposes of this tutorial, we will be putting the sounding payload into the avionics since that is how the real life rocket was.

* **Antenna:** Go into communication and downgrade the antenna to 20 dBm for the same reasons as we did so on the Aerobee, the rocket just won't get that far away, so it doesn't need the gain.

* **Experiments:** Open up the experiments configuration window and add a barometer and thermometer. Make sure to enable them, as well as telemetry analysis, so they will all transmit science automatically.

We should have a pretty nice rocket shape now:

![](https://i.imgur.com/L04GMIJ.png)

## 4: Fins with an Engine Fairing

Select "Procedural Wing Early" and put 4 in symmetry somewhere near the bottom of the tank. Note that you cannot attach fins directly to a fairing, but don't worry, we will fix that in a bit. Hover over the wing's main body and press J to modify them. Let's make a rough shape first, position them, and then fine tune. Set the length to 1.25m, width (root) to 1.5m, width (tip) to 0.05m, and thickness at root and tip to 0.100.  (Remember that FAR doesn't like 0's.)

You should have something roughly fin-shaped now. I colored mine to make their components easier to see:

![](https://i.imgur.com/tZ7CpFD.png)

Turn off angle snap, and using KSP's move tool, click on the fin. Now you can offset it over the fairing. Put it roughly in the middle. Then use the rotate tool to make the base of the fin match up to the fairing. Then offset it again to be flush with the fairing. (Switching from absolute to local helps here) It'll clip into the fairing a little but that's okay.

![](https://i.imgur.com/4QSuX0x.png)

Now that it's positioned, let's make it the final shape. Extend the width (root) to take up most of the fairing's length. (2.150m) Then change the offset so the fins are flush with the bottom of the fairing. (0.925) You might need to use the move tool again for the final fit. When it's all done, all we need to do to adjust the CoL is change the length of the fins. Feel free to reduce the mass strength ratio of the fins to save a little mass if you wish, but it's less critical here compared to an Aerobee. Just make sure they don't break off during the launch!

![](https://i.imgur.com/jYbOhkK.png)

## 5: Dry Center of Mass and RCS Build Aid

Enable the CoM and CoL indicators. There's an additional indicator that can help us, the Dry Center of Mass (DCoM.) This is not a stock KSP feature, but we can use RCS Build Aid for this. Click its icon on the toolbar. It looks like a circle arrow.

Under "resources," make sure nothing is selected. When you select something, you **exclude** it from the dry mass calculation. In other words, you're telling RCS Build Aid it's something that **WILL NOT** be consumed.

Under "markers," click DCoM. Consider clicking ACoM (Average Center of Mass) if you wish. You need to keep the RCS Build Aid window open to keep these markers up. The red marker is the DCoM.

![](https://i.imgur.com/jyDa7qw.png)

* **Dry Center of Mass:** Early engines like the A-4 are very heavy. Notice how far down the CoM moves as the rocket burns fuel? This makes the rocket unstable, especially high in the atmosphere after the engines turn off. Remember how the V-2 came with a 1000kg warhead? Now that it's not there, we have an unstable rocket. The real life V-2's used post war had stability issues as well.

To fix this, we need to add some of that mass back. It may seem to go against everything you know about rocket design to add extra mass that "does nothing," but keep in mind the V-2 was designed assuming a 1000kg mass would be there. We don't need to add all of that back to regain stability, so how about we add 500kg?

* **Lead Ballast:** Open up the avionics since it's functioning as our nose (and that's where the warhead was,) open up the Tank UI and scroll down to leadballast and add it. It will default to use the rest of the internal space, but that's **FAR** too much lead. We only need 43 liters to get our 500kg. Note that lead ballast **DOES NOT** appear as a resource like EC and Sounding Payload. If you pay careful attention to the wet mass of the avionics, you can see that the mass is there.

Adding ballast is undesirable in rocket design, but it is what it is. Sometimes sacrifices are made for balance. Since it's not a resource with a "fuel bar" like everything else in KSP, make sure you remember you put it there when modifying this design for future contracts. You can confirm it's status of existence by opening up the Tank UI in the avionics and scrolling to the bottom and seeing if any is installed.

![](https://i.imgur.com/SZKW4CR.png)

Look at what happened to the DCoM. It moved much higher, and closer to the CoM! This is much healthier for the rocket. Looking at the CoL as it relates to the CoM and DCoM, it seems to be in a good place. We don't need to adjust the fins, for now. We will find out in the sim!

* **Launch Clamp and Staging:** Grab the medium launch clap and attach it to the engine, or alternately use Modular Launch Pads if you want to make it look prettier. Set the staging so the engine fires **first,** then the launch clamp. The engine will need time to spool up to full thrust before we release it, so don't stage both at the same time.

With that, the V-2 is complete! Let's save and sim it!

![](https://i.imgur.com/cQYJtqj.png)

## 6: Flying a Downrange Rocket With Mechjeb

_Note: There are many ways to fly suborbital rockets. This is simply one way to do it. Some use Smart A.S.S. while others fly by hand. Experiment and find what works best for you._

This is a fully-guided rocket, so there's more settings in mechjeb we need to set to automate it. Mechjeb isn't that great with suborbital rockets like this, so we will have to play with it a bit to get a nice, consistent launch profile.

* **Basic Settings:** Make sure the mode is set to "Classic Ascent." Set orbit altitude to 1000km, or some other high number the rocket has no hope of reaching. Mechjeb will shut off the engine too early if the AP reaches this. Set the orbit inclination to "current." Enable autostage, with the delays and "stop at stage" at 0. This is so it automatically spools up the engine and releases the launch clamp.

* **Ascent Path:** At the bottom, select "edit ascent path." This opens up the ascent path editor. We can fine tune the suborbital trajectory with this tool. Make sure "automatic altitude turn" is enabled. Drag the altitude and velocity sliders to the left. This sets the minimum speed before the rocket will start the gravity turn. Early rockets like this have a very high SLT (1.87 at launch in this case,) and can start their gravity turn immediately. Rockets with a lower SLT should have a higher start velocity.

If one of your control axis is pegged like this, then your start velocity is probably too high or too low.

![](https://i.imgur.com/VYurRXa.png)

* **Flight Path:** This can be useful in adjusting the final trajectory higher or lower, in a small way. Set to 20 for now. It's more relevant with orbital class rockets.

* **Turn Shape:** How aggressively the rocket will perform the gravity turn. This is the main setting which will control what kind of flight path you get. For an orbital rocket you generally you want this as low as possible while not overheating or losing too much to drag. It means something different for a suborbital rocket; it decides the ballistic trajectory. Let's set it to 35% for now.

The most efficient pitch that maximizes the downrange distance of something on a ballistic trajectory is 45 degrees. On planetary scales, the ideal number is actually lower than 45 due to the curvature of the Earth. In general 35-45 degrees will produce similar results. That said, we have a minimum altitude of 140km to reach in order to complete the contract, which may require sacrificing some downrange distance. You might have to launch several times to get the numbers dialed in.

## 7: Diagnosing the Flight

![](https://i.imgur.com/7rCMVCh.png)

* **Take Notes:** It can be hard to remember the results of a flight, or changes a rocket might need, so take notes. For example, if one of the fins broke off, write this down to remind yourself to fix it back in the VAB.

It can be useful to have any relevant windows open to monitor the rocket. To make sure it is gathering science and sending it back to KSC, you can pin open the avionics PAW. The EC needs to last until the end of the mission, which in this case is whenever it drops below 40km on the way down (thus no longer gathering science) or it is destroyed by aerodynamic forces. Also it can be useful to have the contracts list open, and watch to make sure you actually complete the contract. **NEVER** assume it will complete the contract, always make sure KSP checks it off. It's easy to miss something, and sometimes the contracts are a little obscure and don't complete the way you expect them too. When you have everything set, press space bar and let mechjeb do the rest of the work.

![](https://i.imgur.com/tPsy4PU.png)

Looking good so far. The best thing to monitor is the nav ball. It's centered on the prograde marker, and none of the gimbal axis' are working very hard to keep the rocket stable.

![](https://i.imgur.com/eL32Uig.png)

After the engine shuts off, we need to make sure it's still stable. It should be flying *mostly* on the prograde, which it is. If it flips it will cause drag and reduce the downrange distance. It's okay to tip in the upper atmosphere (100km) where there isn't much drag.

* **Monitoring Downrange Distance:** Looking at the contract window is a pretty good idea here because we are testing to see if this rocket can complete the contract. Alternatively you can create a custom mechjeb window, add downrange distance to an existing one, or look at the flight recorder.  Follow it through it's flight path and make note of how high and how far downrange it got.

![](https://i.imgur.com/PcYNtpn.png)

This rocket got to 145km altitude and 425km downrange. The contract the tutorial accepted requires 140km altitude and 170km downrange. This completed it! Note that many of these early contracts have an element of randomness to it, so make sure your rocket can complete the contract you accepted.

* **Adjusting The Ascent:** If you need to make a big change to the flight profile, you can change the turn shape. If you didn't reach 140km of altitude, make the turn shape higher. If you didn't reach your downrange target, make it lower. If your rocket is insufficient, it will be unable to hit both targets. You can also adjust it in a more subtle way by changing the flight path angle. Experiment with the settings to find out how they work. You'll find **many** combination of settings that work, so find what works best for you.

![](https://i.imgur.com/JuPjW1T.png)

When you've figured out the right flight profile, it's important to write these numbers down somewhere. Mechjeb has a habit of changing settings between launches, not to mention that different launches might require different settings! For this rocket (and contract,) I'm going to write down:

* **Turn start is 0 m/s**
* **Flight path angle is 20**
* **Turn shape is 35%**
* **Took 315 sounding payload 425km downrange**

Since the downrange performance significantly exceeded the contract, it could probably do a more difficult contract in the future. It can be useful to write down the performance of any rocket so at a glance you'll know what it's capabilities are, rather than having to sim it first to find out.

When you've got the rocket how you want, it's time to tool it. For me, it was about 24k funds. That's quite the sticker shock compared to the Aerobee! The majority of this cost (15.4k) is for the avionics alone, so you can see why I stressed only tooling it once. After tooling, click the launch button to put it in the KCT queue. Unlock any parts it asks for.

## 8: Buying KCT Points

This V-2 is going to take about 245 days to build. That's a lot longer than the Aerobee's 70! Your numbers and dates might a little different than the tutorial's, but don't worry about matching it exactly. As long as it's close-ish, it's fine.

![](https://i.imgur.com/Av82VpW.png)

We have about 71k funds sitting in the bank from the contracts completed by the Aerobees we launched earlier. We can use that money to buy KCT points and invest in our space program to speed up the pace! In the KCT window, click the "upgrades" tab. Here we can buy more points at the cost of 20k each. How many points should we buy?

In RP-1, money that's sitting in the bank is doing nothing to help your space program. Thus, it's best to make use of anything you have, to a point. Obviously we don't want to go bankrupt. It takes experience to learn how much you need to keep in reserve. As a new player, if you mess up and are about to go bankrupt, there is no dishonor in opening the cheat menu with alt-f12 and giving yourself some funds to keep the career going. Just remember your error for the next career!

* **Expensive Investments:** This can include new part unlocks, tooling a new rocket, and KSC facility upgrades. When considering how low of a funds reserve to have, we need to think of any big ticket items we might need to pay for in the near future.

In the very beginning of the game you don't have very many expensive things to pay for, and luckily, we already paid for tooling our new downrange rocket. Building more of them will be much cheaper than the tooling. It should be safe to buy as many KCT points as we can (3) for the cost of 60k funds, leaving us 11k in reserve. We can build many V-2s for 11k, so if the next rocket fails we can build more. If we still need some money, we can accept a second contract for some advance funds.

You have the option to put your points in either the VAB (to make rockets build faster) or in R&D (to make tech research faster.) What you choose is up to you, there is no wrong answer. Put the points in what you think is going too slow. If both are equally "too slow," split the points between them.

* **VAB to R&D Ratio:** This is the investment balance between the two that a player uses at any given time in a career. 1:2 seems most common. What this means is if you have 20 points in the VAB, you have 40 in R&D. This ratio will move a space program forwards at a fast pace. However, as a new player you might think it *too fast.* If so, consider a 1:1 or 1:1.5 ratio. This tutorial will go with a 1:1 ratio.

The VAB to R&D ratio isn't everything. Currently the tutorial career has about 70 days remaining before Post-War Rocketry Testing is complete, which isn't too bad.

![](https://i.imgur.com/1fOa8Y7.png)

It's probably better to put all the points into the VAB for now, to get that 245 day build time down on our V-2. A lot of players like to jump start their space program with some VAB points before putting any into R&D. 10-20 points is a good range. So the points plan is, put 10-20 points into the VAB only, and when rockets seem like they're building nice and fast, put points into R&D only to get the ratio up to 1:1, then go from there.

![](https://i.imgur.com/g7m88Fq.png)

After putting the 3 points into the VAB (for a total of 4) the build time of the V-2 has been reduced to 168 days! That's **much** more tolerable.

![](https://i.imgur.com/67JXMa8.png)

Warp time as required to build the rocket. While building the V-2, research on those new engines finished. It's a good idea to always review what you unlocked as it happens, so you don't forget the new parts you now have. Here we have engine upgrades for both our Aerobee and V-2 rockets! It won't do anything to help the rocket currently under construction, but the next rocket we build can be upgraded!

## 9: What Comes Next

When the rocket is complete, roll it on to the pad. Consider warping to the morning if it's night time so you can see what is going on, which was the case for the tutorial. Carefully review the rocket and its mechjeb settings, then launch! If you simmed it well, then there should be no surprises here. Just use the numbers you wrote down.

(The tutorial's launch went perfectly. It mirrored the above sim.)

If your launch failed, such as having an in-flight engine failure, just put another rocket on the assembly line. You may want to use this opportunity to apply an engine upgrade, if you can afford it!

Before we upgrade our Aerobee and V-2, lets go to Mission Control and pick our next contract, so that we have a mission goal to work towards. To find out what you can and cannot do with your current tech, you'll need to sim some rockets. If you accept a contract you find you cannot do, no harm in declining it so you can pick something else. (Be warned that some contracts cannot be declined once accepted.) Our new engine upgrades open up some contracts, so lets accept "Reach A Suborbital Trajectory and Return." This requires we reach 140km and *return safely.* This is a perfect contract to upgrade our Aerobee for! 

![](https://i.imgur.com/stQB1p7.png)

From here on the tutorial will no longer guide you on exactly what contract to pick, as our paths will likely diverge. Part of the experience of RP-1 (and KSP) is making your own decisions, and learning from your mistakes. There is no "perfect path" through RP-1. At the start you can have up to 2 contracts open at once, so feel free to accept a second contract if you'd like to multi task and earn some extra money from the advance. The next section of the tutorial will discuss how to modify our Aerobee for the contract we just accepted, as well as the others you might find yourself building.