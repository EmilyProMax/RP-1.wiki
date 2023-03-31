![](https://imgur.com/IhXTk7s.png)

_Note: This tutorial is for RP-1 v1.11. As RP-1 is updated, certain parts of this tutorial may become out of date. The intended audience is anyone who is new to RP-1, or simply wants to speed up their early game and beat some historical dates._

_Note 2: This tutorial is under construction._

This document will contain some design ideas for your first few rockets, including discussion of key considerations for each type. It will also look in detail at the first few missions from the VAB (and the SPH), including which ones are critical and which ones are optional.  Lastly, it will look at what technologies you should unlock first (including a discussion of why), examine what technologies are needed for first orbit and first science orbit, and set forth a reasonable path to get there. 

### Table of Contents
**1. New RP-1 Career Settings**
* [Selecting a Difficulty Setting](#selecting-a-difficulty-setting)
* [Choosing a Launch Site & Investing Your KCT Point](#choosing-a-launch-site-and-investing-your-kct-point)
* [Accept Your First Contract](#accept-your-first-contract)

**2. [Overview of Early Rocket Archetypes](#overview-of-early-rocket-archetypes)**

**3. Designing Your First Sounding Rocket**
* [Basic Design](#basic-design)
* [Fuel Tank](#fuel-tank)
* [Avionics](#avionics)
* [Designing Fins](#designing-fins)
* [Adding A Solid Motor](#adding-a-solid-motor)
* [A Word on Ullage](#a-word-on-ullage)
* [Running A Sim](#running-a-sim)

**4. First Launch and Karman Line**
* [KCT Rocket Construction and Launch](#kct-rocket-construction-and-launch)
* [First Launch](#first-launch)
* [Initial Research](#initial-research)
* [Karman Line](#karman-line)

**5. Building a V-2**
* [Basic Design](#basic-design)
* [Engine and Fairing](#engine-and-fairing)
* [Near Earth Avionics](#near-earth-avionics)
* [Fins with an Engine Fairing](#fins-with-an-engine-fairing)
* [Dry Center of Mass and RCS Build Aid](#dry-center-of-mass-and-rcs-build-aid)
* [Flying a Downrange Rocket With Mechjeb](#flying-a-downrange-rocket-with-mechjeb)
* [Diagnosing the Flight](#diagnosing-the-flight)

**6. Next Steps**
* [First Launch After Action Review](#first-launch-after-action-review)
* [But What If Something Went Wrong?](#but-what-if-something-went-wrong)
* [Buying Tech Nodes](#buying-tech-nodes)
* [Accepting More Contracts](#accepting-more-contracts)
* [Purchasing More KCT Upgrade Points](#purchasing-more-kct-upgrade-points)

## §1: New RP-1 Career Settings
_Note: This section may need to be merged with the [existing article](new-rp-1-career-setup)._

### Selecting a Difficulty Setting
So you're starting a new RP-1 career. Congratulations! You have a lot of fun, interesting, and satisfying gameplay ahead of you. Full instructions and recommended settings for a new career can be found [HERE](https://github.com/KSP-RO/RP-0/wiki/New-Career-Settings) but we're going to review a few key items in this tutorial as well. Start a new career and select your desired difficulty: 

* **Easy** is for those who are completely new to RP-1/RO/RSS
* **Normal** is for those new to this version of RP-1
* **Moderate** is for experienced players
* **Hard** is for experienced players who want a challenge

Note that the primary things affected by the difficulty setting are funds and contract completion deadlines, so you'll earn more funds and have more time to complete contracts on easier settings. Normal and above will add crew retirement and training to manage. This tutorial is written based on moderate difficulty, but the gameplay will be similar regardless of what difficulty you choose. You may wish to review and customize the individual difficulty settings. Don't change anything unless you know what you're doing, however. There's a few settings I'd like to bring to your attention:

* **Kerbalism (1)** Set storm probability to 0 and shielding efficiency to 93%. This will provide a more balanced radiation system.
* **RealismOverhaul** This setting determines how many engines are available. Consider setting it lower than "speculative" to limit the amount of engine choices to make it easier for you as you're learning. I recommend "operational" or "prototype."
* **RP-1** Disable X-Plane contracts if you'd rather not build planes. They're harder than rockets, so you may wish to postpone planes until you are comfortable with rockets. If you don't like how the procedural avionics window auto options, you can disable that here.
* **TestFlight** Consider enabling these options for a more realistic (and difficult) experience. Launch pad failures punish particularly unreliable rockets with several engines on the first stage. High dynamic pressure (Q) penalty makes lighting an engine under high Q very difficult, punishes rockets with aggressive launch profiles.

### Choosing a Launch Site and Investing Your KCT Point

After choosing your new career settings you will enter the KSC scene. It's dark because it's night. You can use the warp to sunrise button on the upper left of the screen if you want to be able to see the KSC buildings. The first time you load in you will see a bit of window spam. Carefully close all the windows for now. __DO NOT__ spend your initial KCT upgrade point _unless_ you want to base your career out of Cape Canaveral, Florida. If you prefer to stick with the Cape, skip the next step.

Go into the Tracking Station and select the launch site you want to use. If you click the button in the upper right you can get a list of the launch sites. The button below it will hide them from view if you wish. Your currently selected launch site has a green circle. You'll notice there's still a lot of stations across the Earth. You can disable these from view with the "toggle sites" button along the top of the screen. If you're not sure where to start your career, here are some recommendations based on how difficult the orbital dynamics are:

* **Kourou** is an easy launch site that is particularly relevant if you are playing with Principia for the first time.
* **Cape Canaveral** is a very common launch site of moderate difficulty.
* **Baikonur** is a more difficult launch site for those looking for a challenge 

![](https://i.imgur.com/jLnQyo6.jpg)

Once you have selected your launch site, exit the tracking station then pull up the main KCT window. The KCT toolbar button looks like a gear clock. Everything in RP-1 takes time, which includes building and launching rockets, researching new technology, gathering science, training astronauts, upgrading buildings, and of course, traveling through space. You can speed up the rate you build and research things by investing "KCT points." Each point costs 20k funds. You also earn one for every 20 science you acquire. When you first start, you don't have any points invested.

Notice how "Upgrades" is green? This lets you know you have unspent KCT point(s). Right now our VAB build rate is basically 0 BP/s. Invest your KCT point in the VAB which will increase the build rate to 0.1 BP/s. Future VAB upgrades will be much less effective than this first one.

![](https://i.imgur.com/3rA6x5M.jpg)

### Accept Your First Contract

Go into Mission Control and accept the “First Launch” contract. Always carefully read each contract before accepting it. It may not complete in the way you initially think. Luckily, the First Launch is pretty simple. We need to reach a climb rate greater than 50 m/s, and reach an altitude of 1km. Completing this requires understanding the basic elements of rocket design, so despite the small numbers, it is an important first step.

Before leaving Mission Control, look at the contracts and milestones which are already accepted by selecting the “Active” tab.  We'll talk about these more in a bit, but for now just be aware that there are lots of these sorts of contracts which will automatically be accepted, even during flight, and will serve to reward you for pushing your program farther and faster.

## §2: Overview of Early Rocket Archetypes
There are generally four early rocket types that a new career needs.  Please note that the identifiers are arbitrary and have no connection to any formal rocket naming scheme. Click the links for further information.

* **Sounding Rocket Type 1**
![](https://i.imgur.com/pbVhpci.png)
  * __Construction__: 0.30 m diameter – similar to [WAC-Corporal](https://en.wikipedia.org/wiki/WAC_Corporal)
  * __Typical Missions__: First Flight, Sounding Rocket (Low), Karman Line, Suborbital Return
  * This rocket remains relatively unchanged from prior versions of the tutorial, although the engine now weighs a bit more so performance will be reduced somewhat.

* **Sounding Rocket Type 2**
![](https://i.imgur.com/MyNDF6V.png)
  * __Construction__: 0.38 m diameter – similar to [Aerobee](https://en.wikipedia.org/wiki/Aerobee)
  * __Typical Missions__: Suborbital Return, Early Intermediate Altitude, Low Space Bio Return
  * This rocket is a larger version of the Type 1, with an increased diameter to allow use of the early biological sample container.  To push this larger rocket with confidence, you'll need either the XASR or AJ10-27 engine upgrade.  Note that some players choose to skip this diameter, choosing instead to either put the biological sample capsule onto a 0.30 m rocket and pay the aerodynamic penalty, or place it on a larger Type 3 rocket.

* **Sounding Rocket Type 3**
![](https://i.imgur.com/Gqoa7yK.png)
  * __Construction__: 1.65± m diameter – similar to [A-4](https://en.wikipedia.org/wiki/V-2_rocket)
  * __Typical Missions__: Intermediate Downrange LV, Difficult Altitude, Low Space Film Return
  * Based on WWII-era V-2 rockets with either an RD-100 series or A-4 series engine, this larger sounding rocket has much more capability.  It also takes much longer to build, especially if a controllable probe core is fitted.  There's some flexibility in the rocket diameter - smaller sizes (such as 1.5 m, used in the example rocket) offer cheaper tooling and less drag, but larger sizes (such as 1.8 m) will provide better future growth opportunities.

* **Sounding Rocket Type 4**
![](https://i.imgur.com/qFjYyF7.png)
  * __Construction__: 1.65± m diameter – similar to [WAC-Bumper](https://en.wikipedia.org/wiki/RTV-G-4_Bumper)
  * __Typical Missions__: 3000 km Downrange, Difficult Downrange LV, Late Difficult Altitude
  * Essentially a combination of a Type 3 with a Type 1 or 2 as an upper stage, this two-stage rocket is the most capable of the early sounding rockets.  With just a few early upgrades to engines, tanks, and possibly avionics, it should be possible to easily complete the 3000 km Downrange Contract.  Experienced RP-1 cavemen may also achieve success with a three-stage RD-100 / WAC / WAC design without the upgrades, but it's not recommended.  A stretched and upgraded version of a Type 4 rocket, with better engines, lighter tanks, some RCS, and a third stage added on top, may be good enough to put your first satellite into orbit.  

## §3: Designing Your First Sounding Rocket

_Note: Before we get started building and launching these rockets to complete various contracts, please understand that this walkthrough is offered merely as one way of progressing at a healthy pace when starting a new RP-1 career.  Many will have different ideas, and that's great!  There are many roads to success!_

### Basic Design

We're going to start with a Type 1 sounding rocket, based loosely on the [WAC Corporal](https://en.wikipedia.org/wiki/WAC_Corporal). I'll color each tank a simple solid color to help you see the divisions between the different rocket components. For your rocket, feel free to style it however you want.

When you're building something new and you're not sure where to start, consider looking at a real life rocket and mirror its design. You'd be surprised how well this works in RP-1. Let's look at this aerobee, which is mechanically similar to the WAC Corporal:

![](https://upload.wikimedia.org/wikipedia/commons/9/93/Aerobee_01.jpg)

Starting with the nose, we will call this the "avionics." It will contain the flight electronics, batteries, experiments, and antenna. Below the avionics is the main fuel tank. Below that is the rocket motor. It is flanked by 3 fins. This is the first rocket assembly. Below this is a second rocket. It has a thrust structure (decoupler) on top, then the rocket motor flanked by another 3 fins. Now that we have the general design of the rocket, let's go into the VAB and design it!

Just about everything in RP-1 is either procedural, or allows you to change many aspects of any given part. Unless you know exactly what kind of rocket you are designing, it can be intimidating making these custom parts. For now, let's just place the parts in order and worry about the size second.

All rockets need some form of avionics. There's different kinds of avionics, but we will worry about that later. Avionics usually go at or near the top of the rocket, so let's place that first. It will be a simple metal disk. This is fine for now.

Next we need a fuel tank. You have several options. The procedural tanks (metal cylinders) are the simpler and easier tanks to use, so I recommend starting with those. When you have more experience, consider using the modular tanks (also procedural) which look nicer and are slightly more realistic. Besides appearance, there are four general styles of tanks.

* **Conventional** are heavy, cheap fuel tanks.
* **Isogrid** are significantly lighter than conventional tanks with a slight increase in cost.
* **Balloon** tanks are very light and very expensive, and can't use High Pressure fuels.
* **Service Module** is a heavy, special type of tank used to carry non-fuels, such as batteries, life support, and payloads.

We only have access to conventional and service module tanks in the beginning, and of those, only conventional tanks should be used for fuel. Select one and put it under the avionics. Again we will worry about the shape later.

Finally, we need an engine. Find the Aerobee and attach it under the fuel tank. As you unlock engines, this list can get very long. You may wish to use the search bar or the mod "Janitor's Closet" to clean this list up a bit. I have colored the avionics yellow, and the fuel tank red.

The engine we have chosen will impact many elements of our rocket design. The engine info is somewhat scattered about. You can right click the part and get some engine info. There's a lot of relevant information here.

* **Pressure-Fed** This engine needs high pressure (HP) tanks to function.
* **Ullage** This engine is subject to the movement of fuel within the tank.
* **Ignitions Remaining: 1** This engine only has one ignition.
* **Min Throttle: 100 %** This engine can only operate at 100% throttle.

Click on the "engine" button. This gives us access to the different configs of this engine. If the "purchase" button is grayed out, it means we don't have access to that config yet. You can still select it for planning if you wish. However for now let's stick with the WAC-Corporal. This window has a lot of the same information as the PAW, but it does have something new.

* **Rated Burn Time: 47s** This engine is rated for 47 seconds of burn time. It can go longer, but with increasing risk of failure.

Finally, you can access the "hidden" Test Flight window by middle clicking the engine. There is some more of the same information here, but it does also show us the rated burn time of 47s, and some other info about the reliability of the engine.

![](https://i.imgur.com/tZB4PeS.jpg)

### Fuel Tank

Now that we know what our engine needs, let's configure the tank. First, we need to make it high pressure. Under Real Fuels, change the tank type to HP by clicking the right arrow. Note that sometimes the tank name can wrap around and be somewhat hidden. What we are selecting is the HP version of the Steel Conventional Structure. Near the bottom of the PAW, "Highly Pressurized?" should now be true. Below the tank type is the utilization slider. This selects how much of the internal volume we want to dedicate to the tank. Generally, you want to use the maximum. For this type of tank, it's 75%.

Now we need to put the fuel in. There should be a button under the "tank UI" button to easily fill the tank with the proper mixture of fuel(s) for any engines the craft has. Note that there is a bug where it sometimes does not have the fuel button. To fix this, pull the affected engine off then re-attach it. The button should now appear to fill the tank with Aniline22, IRFNA-III, and Nitrogen.

We need to make this tank rocket-shaped. To do this you can change various aspects of its shape in the Procedural Tanks section of the PAW. A cylinder is a good shape, but this tank is too wide. Let's reduce its diameter to 0.3m. That fits the engine nicely! Use mechjeb's delta-v stats window to see what the burn time of our rocket is.

The rated burn time for this engine is 47 seconds, so we should run it for at least that long. Note that you get 5 "free" seconds before the engine will start to deteriorate. Adding that on gives us 52 seconds. In addition we are going to have a solid engine beneath this one, so a little bit more than 52 seconds will help, with a small hit to reliability. (More on why we are over burning in a bit.) Extending the length of the tank to 3.1m gives us 54.6s of burn time, and that should work great!

If you want to make your rocket look pretty, you can select a pattern for the "sides" and "ends," then press the "open recoloring GUI" button to change the colors. You should have something shaped like this:

![](https://i.imgur.com/LRzzXN7.jpg)

### Avionics

Now we need to configure the avionics and give our rocket a smooth aerodynamic nose. Use the procedural parts section of the PAW to select "smooth cone." Make the top of the cone 0m, and the bottom 0.3m. The longer the nose, the more aerodynamic it generally is. I recommend making noses 5 times longer than they are wide as a good compromise. This means making the nose 1.5m long.

Let's configure the avionics type next. If the window did not auto open or you closed it, select configure in the avionics section. At the top we can select what type of avionics it is. There are several types, and as you research better ones, they start to have increased capabilities. However in general:

* **Near-Earth** is for rockets you fully control, can gimbal, use RCS, etc. Known as "guided" rockets.
* **Science-Core** is for rockets with minimal control. They cannot gimbal, use RCS, etc. Known as "unguided" rockets. Very light and small.
* **Deep-Space** is for fully controlled rockets on the way to the moon and beyond. They can hibernate which shuts down most of the electronics and saves a lot of electricity.

Our WAC-Corporal engine can't gimbal, so we don't need near-earth avionics. Select "science core." A good way to improve your rocket designs is to use a science core if you can make it work with the mission you are trying to accomplish. Set the tech level to "start." The tech levels here work the same as with engines. If the price is grayed out, you can't use it yet. If you hover over any tech level, you can get some info about it. On the bottom we can configure how much EC (batteries) to bring along, and also any extra volume we might want. The volume doesn't matter here since we already have the nose shape we want, but we do want some EC. It takes experience to know how much EC to bring without simming, but a healthy amount for this style of rocket is 100. The big thing to remember is not to fill the empty volume up to the max with EC, that is far too much! Click "apply, preserve dimensions." This will keep our nosecone shape while adding the EC. The rest of the nose cone volume can stay empty, for now.

You can look at the avionics section of the PAW for some info about our configured avionics. Avionics utilization says how much of the internal volume is being used by the avionics. Any empty space is available for EC, payloads, etc. It must be below 100%. If you're having trouble, make sure the avionics are big enough and this is below 100%.

Go to the communication section of the PAW to configure the antenna. Avionics can have an internal antenna, if you wish to use it. To gather science, we need to transmit the data back to KSC, so having working connection is important! Covering RealAntennas is beyond the scope of this tutorial, but the short of it is, to transmit far away we need a powerful antenna, but when transmitting short distances, we can get away with less. Sounding rockets don't go that far, so we don't need a 30 dBm antenna. We can save mass and EC by making it smaller. 20 dBm will work well for this era of rocketry. If you want to use an external antenna, you can disable the internal one to save some mass.

Speaking of science, we should add some experiments to this rocket. You can attach them to the sides of the rocket, but it is cleaner to put them inside the avionics. To do so, go to configuration near the bottom of the PAW. You can put up to 4 experiments inside the avionics. Use the window that popped up to put a thermometer and barometer inside. Whenever considering experiments, carefully read the info about them to make sure they actually apply to the mission you want to use them on! Luckily, these two experiments are cheap and can be used anywhere. However, keep in mind that they only start gathering science at flying high (40km) and above. Below that it will list the science as 0, and this is intended. Go above 40km and you will start seeing the science!

Go to the science part of the PAW. This will show you all the installed experiments. The two we added should be there, along with Telemetry Analysis which is an experiment that avionics come with. They default to off, so let's turn them on now so we don't have to remember later. It will say "waiting" when they are turned on. What this means is the experiments are waiting for new science to appear, and then they will start gathering it automatically. 

![](https://i.imgur.com/VcsEn7v.jpg)

### Designing Fins

It's starting to look like a rocket now! But it's missing something very important, fins. To make it aerodynamically stable, we need to move the Center of Lift (CoL) behind the Center of Mass (CoM.) Use the buttons on the bottom left to turn these indicators on. As you can see, the CoL is very high on the rocket, and that's bad! Find the procedural wing (early) and add 3 in symmetry to the rocket. Don't worry about their position for now. The wings default size is huge compared to this rocket! To configure a procedural wing, hover over the middle of the wing (not the leading or trailing edges) and press "J." All of this may seem intimidating, but don't worry, once you get the hang of how procedural wings work, you can make anything your rocket (or plane) needs!

You can use the colored indicators to change the shape of the wing, or the main window. On the main window, you can use a left click on the boxes at the sides, or along the slider, to make large changes. If you right click, you will make small changes. Note that FAR gets angry if you try to set any values besides "offset" to 0, so avoid doing that at all costs. To start, let's make these wings much shorter. Set the length to 0.500, set the thickness at root and tip to 0.025, and the width at root and tip to 0.050. It's a lot more fin shaped now! You may find it a lot harder to click on, but remember, you need to select the main body, not the leading or trailing edges, and the main body is a lot narrower now.

The fins are still too big. To make them smaller, we need to make the leading and trailing edges smaller. Click on the titles near the bottom of the window to open up new options. I set the leading edge to 0.200/0.050, and the trailing edge to 0.300/0.100. These numbers aren't that important, just worry about making it fin-shaped. Finally, I changed the offset to 0.200 which caused the bottom of the fins to be flat. They should look very close to the above Aerobee reference. Once you're happy with the shape, move the fins to be flat with the bottom of the tank. I color coded the fin's body to be white and the leading and trailing edges to be black to make them easier to see. You should have something like this:

![](https://i.imgur.com/eVUt46T.jpg)

Now all we need to do to adjust the CoL is to change the length of the fins. The CoL marker should be a "healthy" amount below the CoM to be stable. It takes experience (and sims!) to get an idea for what works. As it is, 0.5m length fins seem a little too large, so I'll lower them to 0.4m. Next let's open the fin's PAW. There's a lot of data here, but all we need to worry about is mass-strength multiplier. This allows you to set the strength of the fin at the cost of mass. It takes lots of simming to see how low you can get this. We want to avoid the fins breaking off/overheating due to aerodynamic forces. 0.35 is too high. Let's try 0.20 for now.

![](https://i.imgur.com/V2cIXel.jpg)

### Adding A Solid Motor

The top half of the rocket is done! Now we need to make the solid booster that goes underneath. Select the "hollow interstage" decoupler and place it under the engine. Set the core to "aerobee interstage" and then change the diameter to 0.3m. Set the force percent to 0. We don't want the decoupler bumping the rocket off course. I recommend only using decoupler force in situations where you actually need it, otherwise set it to 0.

Find the Tiny Tim solid rocket motor and add it under the decoupler. It is an engine so you can use the same windows as you did the WAC-Corporal to look at the different stats. You have the option between the 30Klbf and the 50Klbf versions. Their efficiency and delta v is the same. I recommend the 50, but either is fine. You can also recolor the Tiny Tim to match the rest of your rocket if you wish.

Adding the Tiny Tim changed the CoM/CoL relationship, so we need to fix that. Hold Alt to make a copy of the fin you made and put 3 in symmetry at the bottom of the Tiny Tim. Then go to structural tab and add a small launch clamp to the bottom of the Tiny Tim. It should look very close to example images at this point. You can use Modular Launch Pads to add additional parts to make your launch complex look prettier, but for now, these clamps work fine. The last step is figuring out the staging. Let's talk about ullage for a moment.

### A Word on Ullage

Ullage refers to the bubble of gas in a closed container of liquid, such as a fuel tank. In order to keep the feedlines for your engine submerged in fuel and oxidizer, it's important that the ullage stay at the top of the tank. There's several reasons that a fuel tank will not be perfectly full, so there will be cloud of vapor floating above the fuel. Normally during a launch, a combination of gravity and acceleration from the rocket engine will ensure that the feed lines remain submerged in fuel. However, staging events can create problems with ullage if not properly planned for. There are three main ways of dealing with ullage, including hot staging (starting the upper stage while the lower is still burning, as in Soyuz), using ullage motors (small solid rocket motors used to settle propellants at the bottom of the tanks prior to ignition of the upper stage, as in Saturn), and using RCS (typically used only in vacuum or near vacuum conditions, as in Apollo).

On this rocket, if we light the Tiny Tim first, let it burn out, then the WAC-Corporal next, the aerodynamic forces will push against the rocket, slowing it down, and the rocket fuel will slosh to the top of the tank. And if the fuel moves to the top, the bubble moves to the bottom... triggering the dreaded message that you have vapor in your feedlines, likely resulting in a failed mission. To avoid this, we need to light both engines at the same time. Because we have an open interstage decoupler, we can do this for a time, before it overheats. Note that any thrust provided by the WAC-Corporal is blocked by the Tiny Tim, so that is why I recommended adding a little bit beyond "rated burn time plus 5."

The staging should be, stage 1 is both engines and the launch clamp, and stage 0 is the decoupler. With that, the rocket is complete! It should look something like this:

![](https://i.imgur.com/zjYoy0S.jpg)

### Running A Sim

Let's save it and then sim it using the KCT window. Because things are going to happen very quickly during launch, and the fact that this isn't "Kerbal Spacebar Program," we should configure mechjeb to handle this launch. If you haven't yet, there's a few initial settings we need to look at. In the mechjeb settings menu, select "Disabling doesn't kill throttle." In the mechjeb utilities menu, select "RCS for ullage" and _deselect_ "prevent unstable ignitions."

Now open up mechjeb's ascent guidance and then set it to "classic ascent." (The selector is at the bottom of the window.) For orbit altitude, set it to a high number... how about 500km. This is so it won't shut the engines off, since this rocket will never get that high. Enable "autostage" and set the pre and post delays to 0. This will cause the stages to happen exactly on time. Make sure "stop at stage" is set to 0 to ensure mechjeb uses all of the stages we have set up. Hit "engage autopilot." Mechjeb should set the throttle to 100% if it wasn't already there. When you're ready, press spacebar and see how your rocket performs.

The Tiny Tim should burn strong and fast, and when it's done mechjeb will decouple it. Then the rocket should stay pointed (mostly) upwards. If the fins break off or overheat, make them stronger. If the rocket tips over (but the fins are intact) then make them bigger. It's okay for the fins to get hot so long as they don't break off. If all goes well, the rocket should stay pointed (mostly) upwards through the upper atmosphere. Note that once you get to 100km and above, tipping over won't cause any significant aerodynamic drag, so it's nothing to worry about.

Follow the rocket through its flight path, all the way back towards to the ground and under 40km of altitude. Make sure it's transmitting science. Opening the avionics PAW is an easy way to check on this. The experiments should say "running," and you should not be accumulating any data because it's being transmitted back. You can also look through the Kerbalism windows using their toolbar buttons. Don't conclude a simulation or mission until the rocket no longer has any science it can gather or transmit. If it breaks up on the way down, that's okay. When you're done with a rocket, you can press the "Range Safety" button in the avionics PAW which will destroy the rocket and prevent it from impacting the ground.

I'd like to mention residuals and variance. With residuals, you won't be able to use every last drop of fuel. It's normal for some to remain after the engine shuts off. With variance, there is some randomness to how the engine burns fuel. It won't burn the perfect ratio, so you may have more residuals of one resource than another. Pump fed engines are pretty consistent, but pressure fed engines like the Aerobee are considerably less so. What this means is some sounding rockets will go higher than others. Knowing that, don't accept a contract right on the limit of what your rocket can do, because it might have some bad residuals and you won't get the performance you expected.

The goal of this rocket is making it above 100km in order to complete the Karman Line contract (which comes after first launch) so if you did that, you can call this a success! It should easily complete the first launch requirements of 50 m/s and going above 1km. If you found some problems with the design, go back to the VAB and fix them, and then start a new sim. **ALWAYS** sim after any changes! Make sure the rocket completes the mission before you commit to it! Never assume "it will be fine" because that's how you fail contracts. 

![](https://i.imgur.com/sPTd7B2.jpg)

Once you have a working rocket, you need to build it. We can dramatically reduce the time and cost of building the rocket if we pay a one time upfront tooling cost. To do this, open up the RP1 window from its toolbar icon. Tool the parts and then press the launch button. A window will pop up asking you to unlock any parts you haven't yet that this rocket is using, so accept these costs. This will put the rocket in the KCT queue. We're done with the VAB for now, so exit out.

## §4: First Launch and Karman Line

### KCT Rocket Construction and Launch

You can see the progress the rocket's construction in the KCT window's "vessels" tab. If you press the * near a vessel, you can access some advanced functions. If you press the "warp to complete" button, you can speed up time and have it slow down to real time just as your rocket completes, or whatever the next KCT item is. As your space program gets more complex, you will have many things happening at the same time. But for now, all we have going on is this rocket construction.

My rocket will take about 70 days, and yours should be similar. If it's longer, make sure spent your initial KCT point in the VAB, and double check that the rocket is tooled. If you forgot to tool it, scrap the current rocket and start construction after tooling. Let's warp forward to when it's complete.

Once a rocket (or plane) is complete, it will be put into storage. Planes can fly from the runway immediately, but rockets need to be rolled onto the pad first. This takes more time and a token amount of funds. Once you start the roll out process, you can warp forward again to when the rocket is ready. If you change(d) your mind about the launch, you can click the countdown where the roll out button used to be, and this will start rolling the rocket back to storage, and you can modify the rocket in the VAB if you wish. When the rocket is ready you will see a green launch button. You can access the rollback button by holding ALT. If your roll out finished at night, feel free to warp to sunrise so you can see what's going on. (I generally warp to sunrise unless I specifically need to do a night launch.) When you're ready, press launch to transition to the flight scene.

![](https://i.imgur.com/Dl6a0UJ.png)

### First Launch

Hopefully you carefully simmed this launch, as you will for all launches! If so, it's as simple as doing things exactly the same way you did in the sim. Open up mechjeb and make sure it's set up correctly. It has a habit of forgetting/changing settings, so don't assume it will stay the same.

One thing I like to do is open up the PAWs for various rocket parts (avionics, fuel, engine, etc.) and then press the pin button which will keep the windows open, so I can keep track of what's going on. Another window you may wish to open is the TestFlight window, it has a toolbar button that looks like a rocket. It gives you an overview of the reliability of the various engines on your rocket, and it's also a convenient place to read about any ongoing engine failures.

![](https://i.imgur.com/7CgOGH4.png)

When you're ready, launch the rocket. Ideally it will pass the Karman Line (100km), but it doesn't need to. If you get an engine failure, don't worry, so long as it completes the First Launch contract. It looks like mine is going a little above 120km. Like in the sim, follow the rocket through its full flight. So long as it's collecting science, don't abandon it.

While the rocket is coasting, open up the contracts window. Not only have we completed the first launch, but we have completed a bunch of uncrewed speed and altitude milestones as well! Individually their payouts are small, but they add up quickly. When considering contracts, also consider any milestones you may break with it. It might make a contract more appealing!

![](https://i.imgur.com/ZCiXhym.png)

### Initial Research

Back at the KSC, open up the messages window. You can click through all the milestones you completed, and see how much they paid out. You should have a lot more funds than you started with now! Also, you should have a few points of science. It may not seem like much, but it doesn't take much to get started! Let's go into R&D.

![](https://i.imgur.com/92bNWzy.png)

That's quite the tree, isn't it! Feel free to click around and look at all of the things you can (eventually) research. I'd like to talk about a few common misconceptions about the tree before we move on.

First, you've probably noticed a few empty nodes in random places. This is by design. They are called "blue sky" nodes. They represent research that furthers your space program, but didn't produce a new part, engine, etc. A common place to find these is in the electrical nodes. (Looks like a lightning bolt.)

Second, a lot of the nodes at the end of the tree are empty. This is again, by design. These parts haven't been invented IRL, so these nodes are empty. Very few people make it to this part of the tree, so don't let it bother you that there's some empty nodes at the end.

In summary, your install is probably fine and you aren't missing any "mod packs." There are mods that are configured for RP-1 that add more to the tree, but it won't fill in these empty nodes, but rather add to existing ones.

Now that's out of the way, let's talk about the 5 nodes initially available to you. When considering research, carefully review each node so you know what you're researching. It's easy to get lost with constant research, so be deliberate with your choices, both when choosing what to research, and when reviewing something you have just completed. Don't feel tempted to spend every last science point you have. So long as you've got a few things in the research queue, you're doing fine.

In order of highest priority to lowest:

* **Post-War Rocketry Testing** A **critical** upgrade for your fledgling space program. This upgrades your Aerobee and V-2-style rockets, as well as unlocking the XLR11, a rocket plane engine.
* **Post-War Materials Science** Unlocks aluminum fuel tanks, which are **significantly** better than the heavy steel tanks we're using now.
* **Early Tracking Systems** Upgrades the science core to be lighter, which is a great help to Aerobee rockets.
* **Supersonic Plane Development** Optional, useful if you're building planes. Gives you everything you need for supersonic jet and rocket planes. 
* **Early Solid Rocket Engines** Optional, unlocks a few useful solid engines, especially so for Aerobees.

What do we research? Well, it takes experience to know what you need for what contracts. The first major milestone of our space program is the 3000km Downrange Milestone. This contract requires the first three technologies, so let's research those. Add the optional ones if you think you'll use them. You can change your mind at any time and cancel to get your science back. Let's exit out of R&D.

Click on the "tech" tab of KCT. This will show the current research, and what you have queued up. You can change the order or cancel research with the buttons on the left of the window. If you change the order mid-research, the progress you have will be saved. This applies to rocket construction as well.

![](https://i.imgur.com/yIpjREl.png)

### Karman Line

Let's go into mission control. A lot of new contracts have unlocked! I'll do a quick overview of what each contract means and generally requires:

* **Downrange Milestone (3000km)** A major milestone of your space program. Requires a rocket with 6000m/s of ΔV. Fast players get this done as quickly as possible.
* **Karman Line** Our next contract. Requires passing 100km.
* **Altitude Sounding Rockets** An easy, repeatable contract ideally completed by Aerobees. They come in 2 difficulties. Has a 90 day cool down between completions.
* **Downrange Distance LV Development** A repeatable contract typically completed by V-2's or similar. Also has 2 difficulties and a 90 day cool down.
* **X-Planes (Low)** An easy, repeatable contract that a simple plane can complete.
* **Break the Sound Barrier (Crewed)** A major milestone towards getting an astronaut into space. Typically completed with a simple rocket plane or a well-designed jet.

![](https://i.imgur.com/kWOE55n.png)

We can only accept 2 contracts in the beginning. In addition, accepting some contracts locks out others until you complete it, so be cautious about accepting them.

Compared to V-2's and other large rockets, Aerobees are cheap and fast to build. Generally speaking, it is good practice to never build a V-2 when an Aerobee can do the job. We already know our Aerobee can go above 100km, so lets accept that contract and build another Aerobee. If you have any changes you need to make, feel free to make them now. Make sure you sim any changes!

Warp through time as required and launch the rocket again. It only needs to pass 100km, so if it has an engine failure, that's okay. Build another rocket if you need to. Engine failures add DU which makes the engines more reliable. In addition, every launch is gathering science (until you have it all of course,) so not all is lost when a failure occurs. We didn't complete a bunch of new milestones this time, but the contract pays a lot more than the first launch.

My second rocket did a little better than the first. This one got above 130km, and earned more science. Because of variance and residuals, these early Aerobees will vary quite a lot in their performance.

![](https://i.imgur.com/EQIX7BD.png)

As this tutorial continues, you may find yourself increasingly out of sync with where I am, but follow along with the concepts as best you can. Every play through is different! Let's go to mission control and see what we should do next.

Most of the same contracts are there, but a new one has appeared, Suborbital Trajectory & Return. This can easily be done with an Aerobee, but requires getting above 140km first. This is just barely out of the reach of our current rocket. This means we have no more Aerobee contracts until we unlock the new engines. So let's build a V-2 instead!

Of the available contracts, the Downrange Distance LV are the only V-2-style contracts, so they make a good choice for the next contract. However, before you accept it, I recommend backing out and saving your game. Perhaps call the save something like "before accepting contract." This is in case you can't build a rocket that can complete a contract you just accepted.

Many of these contracts have somewhat randomized parameters, so what you see won't exactly match mine. They update over time, but you can spend some reputation to cause a contract to reset immediately and maybe get some better parameters. Luckily reputation doesn't do anything in RP-1, so how you handle this is up to you.

![](https://i.imgur.com/yDCBJw0.png)

My contract, Downrange Distance LV Development (Intermediate,) requires a rocket that can carry 315 units of SoundingPayload 170km downrange. Additionally, the contract requires the rocket be fully controlled (guided) for the first 50s, and we must reach 140km of altitude. Now that we know what we need, let's build a V-2!