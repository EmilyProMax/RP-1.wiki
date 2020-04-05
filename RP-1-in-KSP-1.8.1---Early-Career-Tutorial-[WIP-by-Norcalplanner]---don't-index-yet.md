[Note: The following tutorial is an updated and expanded version of the first launch tutorial originally written for 1.6.1.]

With all the recent changes to RP-1, it's time for a new early game rocket tutorial.  This document will contain some design ideas for your first few rockets, including discussion of key considerations for each type.  It will also look in detail at the first few missions from both the VAB, including which ones are critical and which ones are optional.  Lastly, it will look at what technologies you should unlock first (including a discussion of why), examine what technologies are needed for first orbit and first science orbit, and set forth a reasonable path to get there.

This tutorial is written based on the 1.8.1-TEST branch of RP-1 as it existed on April 2, 2020.  Key mods include Kerbalism, RealAntennas, TestLite, ROEngines, and Taerobee.  The intended audience for this tutorial is anyone who is new to RP-1, or simply wants to speed up their early game and beat some historical dates. 

## Selecting a Difficulty Setting

So you're starting a new RP-1 career.  Congratulations!  You have a lot of fun, interesting, and satisfying gameplay ahead of you.  Start a new career and select your desired difficulty: 

* **Moderate** for experienced players
* **Normal** for those new to this version of RP-1
* **Easy** for those who are completely new to RP-1/RSS/RO and still learning the mechanics
* **Hard** for masochists who have played many careers on moderate and want more challenge

Note that the primary thing affected by the difficulty setting is funds – most other settings are unaffected.  This walkthrough is written based on moderate difficulty, but will point out where things will be different for those on easier settings.

## Choosing a Launch Site and Investing KCT Points

After choosing your new career settings and entering the KSC scene, select the RP-1 preset in KCT. However, do not spend your two initial KCT upgrade points unless you want to base your career out of Cape Canaveral, Florida.  You still have to press the second button on that initial KCT window to proceed, but then simply close the window.  

![](https://i.imgur.com/XgDHaFC.png)

Go into the Tracking Station and select the launch site you wish to use (Brownsville is good for beginners), then pull up the main KCT window and spend the two upgrade points as desired. 

![](https://i.imgur.com/7HKbkWt.png)

How should you spend those two points?  The safest way which preserves the most options is to put one in the VAB, and the other in the SPH.  Each building will then have a build rate of 0.1.  However, if you're more of a rocket person, feel free to put both of the points in the VAB initially for a VAB build rate of 0.115.  The SPH will still jump up to a build rate of 0.1 whenever you invest the first upgrade point in it, even if that occurs months or years after your career has started.

## KRASH Settings

Before building any rockets, update the KRASH simulation costs from the KSC scene so you don't break the bank when testing your designs.  You can either turn the costs off entirely, or set them to something very low.  Here's one way to do it so there will still be a nominal cost for each simulation.

![](https://i.imgur.com/026Qt6K.png)

## Early rocket types

In my experience, there are four early rocket types that a new career needs.  Please note that the identifiers are arbitrary and have no connection to any formal rocket naming scheme.

**Sounding Rocket Type 1 (0.3 m)** – similar to WAC-Corporal

![](https://i.imgur.com/SEy2v0e.png)
Typical Missions: First Flight, Sounding Rocket (Low), Karman Line

This rocket is very similar to the one in the tutorial written for 1.6.1.  Major changes include changes to the nose shape, elimination of TestFlight research teams, and two different thrust profiles for the Tiny Tim.

**Sounding Rocket Type 2 (0.38 m)** – similar to Aerobee

![](https://i.imgur.com/mNEj9Tu.png)
Typical Missions: Suborbital Return, Early Intermediate Altitude, Low Space Bio Return

This rocket is a larger version of the Type 1, with an increased diameter to allow use of the Aerobee Recovery Parachute and the early biological sample container.  To push this larger rocket with confidence, you'll need either the XASR or AJ10-27 engine upgrade.
  
**Sounding Rocket Type 3 (1.65+ m)** – similar to A-4

![](https://i.imgur.com/XLaoLYG.png)
Typical Missions: Intermediate Downrange, Difficult Altitude, Low Space Film Return

Based on WWII-era V-2 rockets, this larger sounding rocket has much more capability.  It also takes much longer to build, especially if a controllable probe core is fitted.  There's some flexibility in the rocket diameter, but larger sizes (such as 1.8 m) will provide better future growth opportunities.

**Sounding Rocket Type 4 (1.65+ m)** – similar to Bumper-WAC 

![](https://i.imgur.com/UY9MXSs.png)
Typical Missions: 3000 km Downrange, Difficult Downrange, Late Difficult Altitude

Essentially a combination of a Type 3 with a Type 1 or 2 as an upper stage, this two-stage rocket is the most capable of the early sounding rockets.  With just the first engine upgrades (XASR and RD-101) and the right profile, it should be possible to complete the 3000 km Downrange Contract.  A stretched and upgraded version of this rocket with a third stage added may be good enough to put your first satellite into orbit.  

Before we get started building and launching these rockets, please understand that this walkthrough is offered merely as one way of progressing at a healthy pace when starting a new RP-1 career.  Many will have different ideas, and that's great!  There are many roads to success!  

### Table of Contents
**1. Designing Your First Sounding Rocket**
* [Probe Core and Tanks](#probe-core-and-tanks)
* [Engines and Burn Times](#engines-and-burn-times)
* [Fins and Drag](#fins-and-drag)
* [Decoupler, Booster, and Clamps](#decoupler-booster-and-clamps)
* [Scientific Experiments](#scientific-experiments)
* [Flight Profile and Testing](#flight-profile-and-testing)

**2. Building a Rocket**
* [Tooling and Building a Copy](#tooling-and-building-a-copy)
* [Speeding Up the VAB](#speeding-up-the-vab)

**3. Additional Thoughts**
* [To Rush or Not To Rush](#to-rush-or-not-to-rush)
* [Stacking Tanks and Overburning](#stacking-tanks-and-overburning)

**4. [Go For Launch](#4-go-for-launch)**

## §1: Designing Your First Sounding Rocket

We're going to start with a Type 1 sounding rocket. Like many good designs, it will be based on a real-life rocket, in this case, the [WAC Corporal](https://en.wikipedia.org/wiki/WAC_Corporal) sounding rocket. 

First, go into Mission Control and accept the “First Launch” contract.  Total payout is a meager 3,600 funds, but we're going to earn a lot more.  Before leaving Mission Control, look at the contracts and milestones which are already accepted by selecting the “Active” tab.  We'll talk about these more in a bit, but for now just be aware that there are lots of these sorts of contracts which will automatically be accepted, even during flight, and will serve to reward you for pushing your program farther and faster.

### Probe Core and Tanks

Enter the VAB, then unlock and select one of the starting sounding rocket probe cores.  The 0.3 m core will always be available, and you may also have a 0.38 m core available if you have Taerobee installed.  Either core will work, but things will be a tiny bit easier with the 0.3 m core to start with, so we'll select that as the root part of our rocket for demonstration purposes.  Next, select Tank I and attach it beneath the probe core.  Right click the tank to bring up the Part Action Window (“PAW”), then select the high pressure variant (“Tank-I-HP”) and use the sliders to match the diameter of the 0.3 m probe core.

_Note: procedural parts are a big thing in RP-1.  You'll spend a lot of time with the PAW open as you design your rockets._

Copy the tank and attach the copy on top of the probe core, then bring up the PAW and choose the “Rounded Cone” shape.  Cycle through the different cone shapes and pick one that looks nice and pointy.  (Spoiler alert: “Peaked #2” is probably going to be the best cone shape from an aerodynamic perspective, so you may wish to choose that.)  Your progress should look something like this:

![](https://i.imgur.com/MsTCGbu.jpg)  

If you want to dive deeper, open up the FAR menu and pull up the Transonic Design tab, and see how the different shapes affect things.  You're looking to make the yellow line (curvature cross-sectional area curve) as smooth as possible.  Here's an example of the FAR window from a bit further along in the rocket's design:  

![](https://i.imgur.com/4hbyO5w.jpg)

### Engines and Burn Times

Unlock the Aerobee engine (also referred to as the WAC-Corporal) and add that to the bottom of the sounding rocket.  Right click each tank and choose the fuel mixture for that engine (which should be Aniline/Furfuryl/IRFNA-III).  Middle-click on the engine to bring up the reliability data from TestFlight, and note the rated burn time of 42 seconds for this engine and 2000 data units (du).  You can always burn five seconds over the rated time without any concern, and can frequently burn longer than that with minimal risk.  If you want to increase the reliability of the engine a bit more, select R&D from the PAW for the Aerobee, then choose the cheapest research option (the top one out of the three).  Note that the maximum du an engine can earn from research is 2500, so your research team is only going to research for a few days then automatically stop.  

_Note: engine burn times and reliability are key considerations in RP-1.  Engine choice and rocket design heavily influence each other, since many early engines have no throttling capability and short burn times.  Many designs, particularly early in career, involve firing the engine longer than the rated burn time._ 

Now either copy the bottom tank and add the copy to the bottom of the rocket, or simply stretch the top and bottom tanks until you get a burn time in the MJ or KER window of around 58 or 59 seconds. (See the Additional Thoughts entry further down for additional discussion of overburning the engine.)  The important thing here is that all tanks on this rocket have the same maximum diameter (0.3 m) and length, so we only have to tool one part.  Before we leave the tanks, set their priority in the PAW so that they will drain bottom to top – this will help keep the CoM higher up in the rocket, making it more stable during launch.

_Note: minimizing tooling costs is important, particularly in the early career.  However, it's still important to tool nearly all of the procedural parts you're going to build, as it greatly reduces cost and speeds up construction time of your rockets.  Also note that the diameter of a part for tooling purposes is the maximum diameter, so the rounded cone and the cylindrical tank are considered the same for tooling purposes._

### Fins and Drag

Now unlock and select the early fixed B9 procedural wing part.  Place four of them around the base of the tank just above the engine.  Press J while over the wing to access the B9 tweakables menu, and make them into small, thin, and very swept fins.  The leading edge should be swept around 60 degrees and the trailing edge swept around 45 degrees.  When you have the shape right, right click on the fins and reduce the strength down to 0.15 or so to save weight.  Here's a screenshot showing what the fins should look like, along with some of the engine R&D choices discussed above:

![](https://i.imgur.com/DZJziLa.jpg)

_Note: minimizing drag, particularly transonic drag, is a key part of this (or any) rocket design, particularly if it will go supersonic deep in the atmosphere.  If the fins are too large or not swept enough, the rocket won't go as high as it otherwise would.  For this early sounding rocket, it can mean the difference between reaching space or not._

### Decoupler, Booster, and Clamps

Add a 0.3m procedural decoupler below the engine (be sure to reduce the impulse and force to zero so staging doesn't knock your rocket off course), then add a Tiny Tim booster beneath that.  Copy and paste another set of your fins to the bottom of the solid booster.  Add a launch clamp, and use the offset tool to position it so that it doesn't interfere with the fins.  Then adjust the staging so that both engines ignite at the same time the launch clamp is released, with the procedural decoupler in the next stage above.  Note that the Tiny Tim only burns for 0.6 seconds, so you'll need to stage almost immediately after launching.

_Note: most SRBs (including the Tiny Tim) can't be throttled in RP-1, similar to most of the early liquid fuel engines.  Some larger SRBs will have thrust curves to prevent the TWR from getting too high near the end of the burn._

We're almost done.  The rocket should look something like this:

![](https://i.imgur.com/yRarZ43.jpg)

This image also shows the tooling, discussed below, but we're not going to tool anything quite yet.

### Scientific Experiments

Lastly, let's put on some science gear.  To keep the cost down on this first rocket and get it built and launched sooner, we're only going to add the thermometer and barometer, which each weigh just one kilo and cost only 1 fund.  Since they have the same weight, place them on either side of the probe core, then use the offset tool to move them to the inside of the probe core.  Here's what it looks like looking down into the probe core:

![](https://i.imgur.com/92Vd4Hv.jpg)

### Flight Profile and Testing

We're going to try and maximize the number of biomes we hit on the initial launch.  Let's angle it a tiny bit to the west, since the Forest biome is closer than the Water biome and easier to hit with our first rocket.  Two “clicks” on the gizmo ought to do it, resulting in an angle around 1.5 degrees.

Now it's time to test your creation.  Press the KRASH button to enter a simulation.  If everything works well, your rocket should leave the atmosphere.  Use [X] Science to see how many biomes you're hitting, and adjust the angle in the VAB slightly if you're either going too far sideways (missing space above Shores) or not far enough sideways (missing some or all of the Forest biomes).

## §2: Building a Rocket

### Tooling and Building a Copy

Once you're satisfied, enter the RP-1 window and go to Tooling.  Choose “Tool all” and watch how the cost and build time of the rocket both plummet.  Hit the launch button to start construction on the rocket.  Before leaving the VAB, we're going to do one more thing.  Save the rocket under a different name, then grab the root part and rotate it 180 degrees so that the rocket is pointing slightly towards the east.  Increase the angle slightly, to 3 or 4 degrees – this rocket will be reponsible for hitting the Water biomes.  Save the new rocket (and do another sim if you want) then launch it as well.

_Note: building multiple copies of a rocket is common in RP-1, especially with new designs when engine reliability may not be the best, or when you're trying to launch during a certain transfer window.  It's also important to keep the VAB busy all the time to maximize your career's progress.  In this case, we want the VAB to start building the second rocket while the first one is being rolled out to the launch pad._  

### Speeding Up the VAB

Exit the VAB.  If you've followed these instructions, you should have between 20,500 and 20,700 funds in your account.  Bring up the Upgrades tab in KCT, and [gulp] spend 20,000 funds on an upgrade point, leaving you almost broke.  Use the upgrade point to increase the build rate of the VAB.  Your sounding rocket should now take less than 60 days to build.  Your KCT build menu after buying the VAB upgrade should look something like this:

![](https://i.imgur.com/FspNMsl.png)

If you feel like living life even closer to the edge, you can rush build your rocket a bit by selecting the asterisk next to it in the build queue.  However, I wouldn't recommend it unless you're participating in a Race Into Space competition.  Keep in mind that any R&D you're doing on the Aerobee will cost a bit of funds, and it will take 40 to 50 funds to integrate and roll out your rocket once it's built.

## §3: Additional Thoughts

### To Rush or Not To Rush

Rushing a rocket can be useful to speed up the build time, reducing the build time by 40% at the cost of increasing the rocket's cost by 500%.  As applied to this first sounding rocket, rushing it five times will only cost 400 additional funds, and result in a launch that is a week sooner compared to buying an upgrade point for 20,000 (48 days for rushing vs. 55 days for upgrading the VAB).

Either is a valid strategy at this point in a career.  However, long term rushing should be minimized, particularly as the rocket costs begin to rise.  Investing in the VAB build rate will not only speed up all future rockets, but it will also speed up the rate of integration and rollout, as well as the construction speed for KSC upgrades.  As an example using this first rocket, integration and rollout is 1 day 18 hours if the rocket is rushed and the VAB is not upgraded, compared to 1 day 4 hours if the VAB is upgraded.

My own personal rule of thumb (outside of a Race Into Space competition) is to not rush more than 10% of the total value of the contract that the rocket is designed for.  Using the second mission “Karman Line” contract as an example, the total payout is 28,800 funds.  Rushing the second sounding rocket the maximum of 5 times clearly makes sense in this instance, since the total rushing cost is only 400 funds.

Of course, the absolute fastest way is to do both.  If you're careful with what parts you unlock, and fire the engineer and scientist at the beginning of your career (which is a whole separate topic) it's possible to buy the upgrade point AND rush that first rocket 3 or 4 times.

### Stacking Tanks and Overburning

Stacking tanks isn't the most realistic way of building rockets.  Ideally all tanks should be monolithic for whatever size is needed.  If you don't like the idea of stacking multiple tanks beneath the probe core, simply tool a single tank 1.4 m in length, placing a cone version on top of the sounding core and one beneath it.  This will also reduce the overburning of the engine from 17 seconds down to 11 seconds or so, since some may not feel comfortable overburning the rocket engine quite as much as originally recommended.  These changes will reduce the rocket's maximum height to less than 160 km, and therefore miss one or two additional milestones that otherwise would have been reached, but it's a safer and more conservative design.  Here's a screenshot of what this alternate rocket design looks like:  

![](https://i.imgur.com/N4E9tJe.png)


## §4: Go For Launch!

Press “Warp to Complete” to fast forward to when your rocket is done, then press the green “Rollout” button next to your completed rocket.  Warp to Complete again to fast forward to the rocket being on the pad.  If it's night time, warp to morning so you can enjoy the visuals of your first RP-1 rocket launch.  Press the green “Launch” button to get this party started!  Here's what the demonstration rocket looks like on the pad, with info windows showing:

![](https://i.imgur.com/zKxDaKi.jpg)

Double check your staging, throttle up, take a screenshot or two for posterity, and make sure that the [X] Science window is open to help you harvest all the science you can.  Press the space bar to launch, then press it again the moment the SRB burns out.  If you have the Test Flight window open, you can see how engine reliability is lower right at the beginning, and it will start to go down further once the Aerobee has burned for at least 47 seconds:

![](https://i.imgur.com/D3CywaH.jpg)  

Gather and transmit all the science you can.  You'll see a number of notifications blinking in the corner; most of these are the auto-accepted contracts and milestones we mentioned earlier.  You'll be blowing through these, collecting lots of funds and setting many new records for height and speed during this launch.  If the angle is correct, you'll hit the three Shores biomes (flying low, flying high, and space low above) on the way up, and the three Forest biomes on the way down.  Your nosecone and fins may burn off and explode as you enter the lower atmosphere, but the probe core should last long enough to transmit all the science.

Congratulations!  Your first flight is complete!  You're on your way! 