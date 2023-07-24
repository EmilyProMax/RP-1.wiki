Congratulations on launching your first rocket! Now it's time to start building bigger and bigger rockets.

* [Next Contracts](#next-contracts)

**1. Building a V-2**
* [V-2 Basic Design](#v-2-basic-design)
* [Engine and Fairing](#engine-and-fairing)
* [Near Earth Avionics](#near-earth-avionics)
* [Fins with an Engine Fairing](#fins-with-an-engine-fairing)
* [Dry Center of Mass and RCS Build Aid](#dry-center-of-mass-and-rcs-build-aid)
* [Flying a Downrange Rocket With Mechjeb](#flying-a-downrange-rocket-with-mechjeb)
* [Diagnosing the Flight](#diagnosing-the-flight)

**2. Next Steps**
* [First Launch After Action Review](#first-launch-after-action-review)
* [But What If Something Went Wrong?](#but-what-if-something-went-wrong)
* [Buying Tech Nodes](#buying-tech-nodes)
* [Accepting More Contracts](#accepting-more-contracts)

### Next Contracts

If you didn't break the Karman line you should have come very close. Try launching your rocket again; you probably were just unlucky with residuals and variance. As this tutorial continues, you may find yourself increasingly out of sync with where I am, but follow along with the concepts as best you can. Every play through is different! Let's go to mission control and see what we should do next.

* **Downrange Milestone (3000km)** A major milestone of your space program. Requires a rocket with 6000m/s of ΔV. Fast players get this done as quickly as possible.
* **Altitude Sounding Rockets** An easy, repeatable contract ideally completed by Aerobees. They come in 2 difficulties. Has a 90 day cool down between completions. These contracts are optional, and while they do not get you closer to completing a program, they do grant confidence.
* **Downrange Distance LV Development** A repeatable contract typically completed by V-2's or similar. Also has 2 difficulties and a 120 day cool down. These contracts are optional, and while they do not get you closer to completing a program, they do grant confidence.
* **Suborbital Return** Can be completed by an Aerobee with tech upgrades, or a V-2. Add a parachute and safely recover to Earth. This will provide some early science as well. This contract is required.
* **Low Space Biological Sample** Can be completed by an Aerobee with tech upgrades, or a V-2, but requires Early Tracking Systems to unlock the Bio Sample capsule. After the first mission. The first of these contracts is required, but there are some optional ones afterwards that grant confidence (with increasing requirements).
* **Low Space Film Return** Requires a V-2-class rocket. The first of these contracts is required, but there are some optional ones afterwards that grant confidence (with increasing requirements).

Note that accepting one of these early contracts generally prevents accepting any others. X-Plane contracts (had the X-Planes program been taken instead of both rocketry programs) do not conflict. Once you accept a sounding rocket contract, the others disappear, but will reappear once the accept contract is completed or aborted.

Compared to V-2's and other large rockets, Aerobees are cheap and fast to build. Generally speaking, it is good practice to never build a V-2 when an Aerobee can do the job. This is especially true because they are built in different LCs, and therefore can be built in parallel.

Before accepting any new contract, I recommend backing out and saving your game. Perhaps call the save something like "before accepting contract." This is in case you can't build a rocket that can complete a contract you just accepted.

Many of these contracts have somewhat randomized parameters, so what you see won't exactly match mine. They update over time, but you can decline a contract to cause it reset immediately and maybe get some better parameters.

![](https://i.imgur.com/yDCBJw0.png)

My contract, Downrange Distance LV Development (Intermediate,) requires a rocket that can carry 315 units of SoundingPayload 170km downrange. Additionally, the contract requires the rocket be fully controlled (guided) for the first 50s, and we must reach 140km of altitude. Now that we know what we need, let's build a V-2!

## §1: Building a V-2

This rocket is much larger, but we can use the same design process as the Aerobee which will get us most of the way there. First, let's review the construction of a V-2:

![](https://upload.wikimedia.org/wikipedia/commons/7/79/Esquema_de_la_V-2.jpg)

The tip of the rocket will again be the "avionics," which is similar in many ways to the Aerobee, just larger. It will contain the the flight electronics, batteries, experiments, and antenna. Note that the V-2 has something _special_ that the Aerobee doesn't: a **warhead.** RP-1 is peaceful so we have no use for explosives, but it's important to remember that a 1000kg warhead _was there._

Below the avionics is the fuel tank(s), and below that is the engine. The V-2 has 4 fins in addition to a boat-tail fairing. The fairing is optional, but it looks nice, and it might have some aerodynamic benefits. Notice how the fins are mounted near the engine? A fairing will allow us to cleanly do this. If we mount the fins near the bottom of the tank, they will be too high up on the rocket, and it will be unstable.

V-2's were known for their instability, so this is probably the biggest problem you need to solve with this rocket. Now that the warhead has been removed, it's only going to be worse. More on that later, let's go to the VAB!

### V-2 Basic Design

We're going to put this together in a similar way to the Aerobee, but let's start a new rocket. Like before start with avionics, but don't worry about configuring it for now. Put a fuel tank underneath. In the payload tab, find the boat-tail adapter, press S twice to flip it upside down, then attach it to the fuel tank.

You have a choice between the A-4 and the RD-100 engines. They're similar, so choose what you like. If you're doing an American play through, pick the A-4. If you're doing Soviet or otherwise don't care, the RD-100 is probably the better choice. Attach your choice on the node directly next to the fairing base (not the floating node.)

You should have something like this:

![](https://i.imgur.com/tFI1ac1.png)

### Engine and Fairing

Now that we have the basic components, let's build upwards. Click through the engine's windows to figure out what it needs to operate:

* **Ullage** This engine is subject to the movement of fuel within the tank.
* **Ignitions Remaining: Ground Support Clamps** This engine only has one ignition, and it must be lit on the ground, attached to a launch clamp.
* **Min Throttle: 100** % This engine can only operate at 100% throttle.
* **Rated Burn Time: 70s** This engine is rated for 70 seconds of burn time. It can go longer, but with increasing risk of failure.

The big differences compared to the Aerobee is that it **does not** require HP tanks, and that it **MUST** ignite from a launch clamp.

Now that we know that, let's cover the engine in a fairing. Set the fairing nodes to 2, set symmetry count to 1, pick a procedural fairing, flip it upside down (remember we flipped the boat-tail base,) then attach it. This should put a fairing only on one side, allowing us to more easily see what we are doing.

![](https://i.imgur.com/Q0JP95Z.png)

While still in the boat-tail base PAW, adjust the length to get near the bottom of the engine. I used 2.9m. Then adjust "top" to narrow the bottom of the fairing (it's upside down remember.) I set it to 0.9m. Adjust the size of the base for a snug fit with the engine. I went with 1.5m. You should have 1/2 of a nice, smooth fairing now!

Make sure "disable crossfeed" is **NOT** clicked. Fuel needs to flow through this part to make it to the engine.

![](https://i.imgur.com/iOnsioI.png)

When you're happy, take the fairing off the base plate, set symmetry to 2, then put it back on. It should smoothly cover the engine. Now open the PAW for the fairing. Disable "Fairing Decoupler." It's cheaper and lighter when it doesn't decouple, and after all, this doesn't need to decouple, so why make it that way?

At the bottom you can select the different styles, and if using the recolorable fairings, you can open the recolor GUI and style them as you like. I made mine orange for visibility and to separate it from the fuel tank, but color yours as you like. You can select "toggle open/closed" to open the fairings to see the engine underneath if you need to. It will be closed during flight.

![](https://i.imgur.com/DflVUHG.png)

Now that we know the width of the fairing, we know how big to make the fuel tank. Match it in size (mine is 1.5m.) Make sure you're not using HP tanks. Highly Pressurized should say "false." Make sure utilization is maxed. For this style of tank it is 83%. Now add the fuel. If the button isn't there, open the fairings with the "toggle open/closed" button, unhook and reattach the engine, and the fuel button should reappear. Now we need to lengthen the tank to get the full burn time of the engine. This engine has a burn time of 70s, plus the 5 free seconds, so we need at least 75 seconds. There's no solid underneath, so we don't need to add any extra time for that, but a little extra won't hurt! I set my tank to a length of 6.4m, which gets 76.2s of burn time.

![](https://i.imgur.com/OMpzl4Z.png)

### Near Earth Avionics

Time for the avionics. Like the Aerobee, this will function as our nose cone, so let's make it nose cone-shaped. Select "smooth cone," set the top to 0 and the bottom to 1.5m. How long to make it is up to you. The V-2 is a much more powerful rocket, and isn't as sensitive to optimization like the Aerobee is, so we don't need a nose that is 5 times longer than it is wide. How about 3 times? That means a nose that is 4.5m long.

Open up the avionics config window if it's not already open. Set the avionics to "near earth." Near earth avionics differ in that you need to select a controllable mass. Controlling more mass requires heavier avionics, but the heavier it gets, the more efficiently it controls compared to it's own mass. I say this because deciding how much to control is an important decision.

You might think the best thing to do is set the controllable mass to the mass of the rocket... and that is certainly ideal... for this rocket. But what about other rockets? Avionics (especially near earth/deep space) are very expensive. You don't want to tool this any more than you have to. If we set controllable mass to the maximum of the launch pad (20t,) then we know that no matter what rockets we design in the future, the avionics we tool here will work there as well.

There is a mass penalty, but not as much as you might expect. 15t avionics are 392kg, and the rocket's ΔV is 3379 m/s. With 20t avionics it's 435kg and the ΔV is 3352 m/s. A small price to pay if it means we only have to tool these avionics once! So I recommend setting the controllable mass to 20t.

As far as EC goes, near earth uses a lot more EC than a science core, so 400 is a healthy amount. Additional tank volume doesn't matter since we already have a nose cone shape, so select apply (preserve dimensions.)

If you look in the PAW you can see some info on our avionics, such as the utilization of 19%, meaning we have the rest of the space for payload. My contract requires 315 units (liters,) and although yours might be different, the process is the same.

Under "real fuels" click the Tank UI button. This opens up the window to manually add any resources you like. At the top it will say info about how much volume is left for resources. My tank has 536l available. Scroll down to the bottom and find "SoundingPayload." Click add. It will default to the maximum available space. Manually type in what your contract requires and click update. The payload should now appear as a resource in the avionics. You can click the Tank UI button again to make the window close.

If the avionics doesn't have enough space, you can add a thin **HP** tank between the avionics and fuel tank to get the rest of the payload in the rocket. Alternatively you can lengthen the avionics, which will increase the internal volume available. 

Go into communication and downgrade the antenna to 20 dBm for the same reasons as we did so on the Aerobee, the rocket just won't get that far away, so it doesn't need the gain.

Like you did with the Aerobee, open up the experiments configuration window and add a barometer and thermometer. Make sure to enable them so they will transmit science automatically.

We should have a pretty nice rocket shape now:

![](https://i.imgur.com/L04GMIJ.png)

### Fins with an Engine Fairing

Now it's time for the fins. Select "Procedural Wing Early" and put 4 in symmetry somewhere near the bottom of the tank. Note that you cannot attach fins directly to a fairing, but don't worry we will fix that in a bit. Hover over the wing's main body and press J to modify them. Let's make a rough shape first, position them, and then fine tune. Set the length to 1.25m, width (root) to 1.5m, width (tip) to 0.05m, and thickness at root and tip to 0.100.  (Remember that FAR doesn't like 0's.)

You should have something roughly fin-shaped now. I colored mine to make their components easier to see:

![](https://i.imgur.com/tZ7CpFD.png)

Turn off angle snap, and using KSP's move tool, click on the fin. Now you can offset it over the fairing. Put it roughly in the middle. Then use the rotate tool to make the base of the fin match up to the fairing. Then offset it again to be flush with the fairing. (Switching from absolute to local helps here) It'll clip into the fairing a little but that's okay.

![](https://i.imgur.com/4QSuX0x.png)

Now that it's positioned, let's make it the final shape. Extend the width (root) to take up most of the fairing's length. (2.150m) Then change the offset so the fins are flush with the bottom of the fairing. (0.925) You might need to use the move tool again for the final fit. When it's all done, all we need to do to adjust the CoL is change the length of the fins. Feel free to reduce the mass strength ratio of the fins to save a little mass if you wish, but it's less critical here compared to an Aerobee. Just make sure they don't break off during the launch!

![](https://i.imgur.com/jYbOhkK.png)

### Dry Center of Mass and RCS Build Aid

Enable the CoM and CoL indicators. There's an additional indicator that can help us, the Dry Center of Mass (DCoM.) This is not a stock KSP feature, but we can use RCS Build Aid for this. Click its icon on the toolbar. It looks like a circle arrow.

Under "resources," make sure nothing is selected. When you select something, you **exclude** it from the dry mass calculation. In other words, you're telling RCS Build Aid it's something that **WILL NOT** be consumed.

Under "markers," click DCoM. Consider clicking ACoM (Average Center of Mass) if you wish. You need to keep the RCS Build Aid window open to keep these markers up. The red marker is the DCoM.

![](https://i.imgur.com/jyDa7qw.png)

Notice how far down the CoM moves as the rocket burns fuel? This is because early engines like the A-4 are very heavy. This makes the rocket unstable, especially high in the atmosphere after the engines turn off. These rockets were known to tumble. Remember how the V-2 came with a 1000kg warhead? Now that it's not there, we have an unstable rocket.

To fix this, we need to add some of that mass back. It may seem to go against everything you know about rocket design to add extra mass that "does nothing," but keep in mind the V-2 was designed assuming that 1000kg mass would be there. We don't need to add all of that back to regain stability, so how about we add 500kg?

To do this we add a resource called "leadballast." Open up the avionics since it's functioning as our nose (and that's where the warhead was,) open up the Tank UI again and scroll down to leadballast. It will default to use the rest of the internal space, but thats **FAR** too much lead. We only need 43 liters to get our 500kg. (Note that lead ballast **DOES NOT** appear as a resource like EC and Sounding Payload. If you pay careful attention to the wet mass of the avionics, you can see that the mass is there.)

![](https://i.imgur.com/SZKW4CR.png)

Look at what happened to the DCoM. It moved much higher, and closer to the CoM! This is much healthier for the rocket. Looking at the CoL as it relates to the CoM and DCoM, it seems to be in a good place. We don't need to adjust the fins, for now. We will find out in the sim!

Finally, we need a launch clamp. Grab the medium launch clap and attach it to the engine, or alternately use Modular Launch Pads if you want to make it look prettier. Set the staging so the engine fires **first,** then the launch clamp. The engine will need time to spool up to full thrust before we release it, so don't stage both at the same time.

With that, the V-2 is complete! Let's save and sim it!

![](https://i.imgur.com/cQYJtqj.png)

### Flying a Downrange Rocket With Mechjeb

_Note: There are many ways to fly suborbital rockets. This is simply the way I do it. Some use Smart A.S.S. while others fly by hand. Experiment and find what works best for you._

This is a fully-guided rocket, so there's more settings in mechjeb we need to set to automate it. Mechjeb isn't that great with suborbital rockets like this, so we will have to play with it a bit to get a nice, consistent launch profile.

Set orbit altitude to 1000km, or some other high number. This is just so mechjeb won't shut the engine off. Set the orbit inclination to "current." Set limit AoA to 5. What this does is limit how aggressively the rocket can steer. Enable autostage, with the delays and "stop at stage" at 0. This is so it stages on time and doesn't stop until it's used all stages. This rocket is pretty simple, but still, it's last stage is 0 so we need to make sure that's set.

At the bottom, select "edit ascent path." This opens up the ascent path editor. We can fine tune the suborbital trajectory with this tool. Make sure "automatic altitude turn" is enabled. Use the velocity slider to select 27 m/s (or something close.) This sets the minimum speed before the rocket will start the gravity turn. Since early rockets like this have a very high TWR (2.15 at launch in this case,) which is far too high to be useful, we need to mitigate that the best we can by tipping over **immediately.** Rockets with a more modest TWR would quickly hit the ground with this kind of number, but here it works!

Leave "flight path angle" at 0 for now. This can be useful in adjusting the final trajectory upwards for orbital rockets that use classic ascent guidance. You won't use it much/at all, but it's there if you need it.

"Turn shape" adjusts how aggressively the rocket will perform the gravity turn. For an orbital rocket you generally you want this as low (hot) as possible while not overheating, losing too much to drag, etc. It means something different for a suborbital rocket: it decides the ballistic trajectory. By setting the number higher, you trade downrange performance for altitude, and by setting the number lower, you trade altitude for downrange performance.

Let's set it to 30% for now. We will have to sim it to see how it works.

With that, mechjeb is configured. There's a couple of things to look out for, as they might require changing the ascent path numbers. The best thing you can do is look at the nav ball. The prograde marker's circle is roughly 10 degrees wide, which is a useful number. Since we have limited AoA to 5, it means if we're maxed out on that, the rocket will be pointed near the edge of the prograde marker. This can be a hint of a problem.

This launch won't be entirely automated. We will need to help mechjeb a little. If we let the launch take it's course uninterrupted, it will not have an ideal flight path for our contract. We can modify that by, at some point in the flight, setting the "limit AoA" number to 0. What this will do is prevent the rocket from doing any more steering, other than to stay on the prograde marker. This won't end the gravity turn, but it will give us some control on the final flight pitch at engine burnout. This pitch is an important thing we can do to control the downrange performance of our rocket.

The most efficient pitch to send something on a ballistic trajectory to maximize downrange distance is 45 degrees, so we want the pitch at burnout to be close to 45 degrees. We can do this by setting the AoA limit to 0 at a certain point in the flight. What I like to do is pay attention to the rocket's current pitch, either through the mechjeb window or the nav ball itself. For this rocket, when it gets to 55 degrees, change the AoA limit in mechjeb to 0. The text should be green, showing the limit is in effect. This has an additional effect beyond downrange distance. By lining up the nose of the rocket with prograde, it will be stable when the engine shuts off

In review, to launch the rocket, we enable mechjeb and press spacebar. Mechjeb will handle flying the rocket. When the pitch gets to 55 degrees, change the AoA limit to 0. That's it!

Let's launch the rocket and see what happens, paying close attention to the nav ball and prograde markers. You might have to launch several times to figure out how this works, and to get the numbers dialed in. Every time you launch, make sure the AoA limit is set to 5. It's easy to forget you set it to 0 on a previous launch!

### Diagnosing the Flight

![](https://i.imgur.com/jN3Yk23.png)

Looking stable! Ideally after the engine shuts off, it should stay stable and not flip, which causes drag and reduces the downrange performance. It's okay to tip in the upper atmosphere (100km) where there isn't much drag. There's a couple of different ways to see how far downrange your rocket is. You can create a custom mechjeb window (or add it to an existing one,) look at the contract window if you have a downrange contract, or look at the flight recorder. Looking at the contract window is a pretty good idea here because we are testing to see if this rocket can complete the contract. Follow it through it's flight path and make note of how high and how far downrange it got.

My rocket got to 113km altitude and 421km downrange. This **did not** complete the contract, so this needs to be fixed. The contract requires 140km altitude and 170km downrange.

Here's a couple of situations you might have noticed during launch and what they mean:

![](https://i.imgur.com/seCKpHU.png)

The turn speed is far too high (107 m/s.) The rocket is pegged in yaw, and it can't turn as fast as it wants. I would show you what having this number too low looks like, but even at 1 m/s this rocket is functional! Basically the nav ball would be reversed. The rocket would be trying desperately to slow the gravity turn. If set correctly, the rocket should be pointed close to the center of prograde for all of the launch.

If the turn shape is wrong, the performance will be poor. It will either go too high and be short on downrange if the turn shape is too mellow...

Or go too low and be short on altitude (and maybe burn up) if the turn shape is too aggressive.

If everything seems good, but the flight profile isn't quite right, you can adjust it in a more subtle way by changing when you set the AoA limit to 0. You can trade altitude for downrange by limiting the AoA later in flight, or trade downrange for altitude by doing the opposite.

Since this rocket flew well, but had *far* more downrange than it needed, we can trade some of that for altitude so we complete the contract. This is a fairly large change, so let's adjust the turn shape to 40%.

After the change, the rocket topped out at 146km altitude with 400km of downrange. This completed the contract! The turn shape could probably be a little higher than 40%, but this is good enough!

![](https://i.imgur.com/JuPjW1T.png)

When you've figured out the right flight profile, it's important to write these numbers down somewhere. Mechjeb has a habit of changing settings between launches, not to mention that different launches might require different settings! For this rocket (and contract,) I'm going to write down:

* **Turn start is 27 m/s**
* **Turn shape is 40%**
* **AoA limit when at 55 degrees pitch**

Since the downrange performance significantly exceeded the contract, it could probably do a more difficult contract in the future, but that's for a different sim! When you've got the rocket how you want, it's time to tool it. For me, it was about 24k funds. That's quite the sticker shock compared to the Aerobee! The majority of this cost (15.4k) is for the avionics alone, so you can see why I stressed only tooling it once. After tooling, click the launch button to put it in the KCT queue. Unlock any parts it asks for.

---

## §2: Next Steps
### First Launch After Action Review
If everything went well, then the rocket should have reached space and you've completed a lot of milestone contracts.  This example rocket broke all speed milestones up to 1,200 m/s, all the altitude milestones up to 140 km, and we gathered over five points worth of science.  

### But What If Something Went Wrong?
Maybe TestLite decided that your rocket engine would have a bad day.  Maybe staging was incorrect, or maybe the experiments weren't on.  That's OK!  It's why we have a backup rocket under construction (or can easily add a backup rocket to the queue).  Add another rocket to the queue as insurance for the second flight if desired, or simply roll the dice and hope that the second launch will work better than the first.  But first, let's start researching some science.

### Buying Tech Nodes
_Note: This subsection may need to be merged with the [existing article](Researching-Technologies)._

Head into the R&D complex.  If us devs have done our job right, there should be no single best technology to research first.  Post-War Rocketry Testing (located in the middle of the tree) will give you better rocket engines, Post-War Materials Science will give you lighter fuel tanks, Early Tracking Systems will give lighter avionics and unlock the bio capsule for some more contracts, and Early Solid Rocket Engines is cheap and will improve the capacity of type-1 sounding rockets. Supersonic plane development is good if you've taken X-planes, but that program isn't recommended for beginners.   These nodes will be helpful in your quest to launch heavier payloads further, thereby allowing you to obtain more science and reputation at the beginning of your career and making later contracts easier.  

### Accepting More Contracts
After exiting the R&D complex, head back into Mission Control and look at the available contracts.  The next key contract to accept is "Karman Line".  Not only does it have a large payout, but it can be completed by the rocket you already have under construction.  Other lucrative contract opportunities will be opened up once you complete it.  

After accepting Karman Line, you may wish to also accept the "Downrange Milestone (3000km)" contract if your first rocket made it to space.  You won't be completing this for a little while, but the 19,000 fund advance and the lack of a deadline make it free money at this point.  Alternately, if you're planning on launching a supersonic plane soon (or have already launched one and will be launching it again after recovering it to the SPH), accept the "Break the Sound Barrier" contract. _Note: Advances and payouts for all these contracts will be higher if playing on normal or easy._

If your first rocket didn't break 100 km due to an engine failure or other reason, then the "Altitude Sounding Rocket (Low)" contract should also be available.  Accept it if offered, and wait a little while to accept the 3000 km downrange contract.

### Purchasing More KCT Upgrade Points
_Note: This subsection may need to be merged with the [existing article](Upgrading-the-VAB-and-R&D-Complex-with-KCT-Upgrade-Points)._

Between the rewards earned from the first flight (if it went well) and the advances for the newly accepted contracts, you should now have over 40,000 funds.  Exit Mission Control and go into the KCT window.  Purchase two KCT upgrade points (or more if playing on normal or easy), and spend them on improving the VAB and/or the R&D complex. Let's discuss the options:

* **Two points into R&D.** Putting a lot of points into R&D early will speed up your initial research, bringing new techs like the XASR engine and lighter fuel tanks to your door sooner.
* **Two points into VAB.** Further speeding up the VAB will increase the pace of new rocket construction, allowing you to fly more missions (including more complex and lucrative missions) in the same amount of time.
* **One point each into R&D and VAB.**  Splitting the baby, speeding up each a little bit.

The choice is up to you, but I recommend that you put both points into the VAB.  While new tech is important, recent races with the single build queue have demonstrated that your career will progress more quickly if you place the first few points into the VAB to increase your program's launch tempo.  Then, once you've sped up your VAB a bit (around 6 or 8 points invested in your VAB), start investing points into R&D as well, but at a lower rate until it's time to accept the first orbital contracts.  Note that this gets into areas of personal play style and preferences, so players may have strongly held differences of opinion regarding what should be prioritized in the first year.  Whatever you do, don't let your funds balance just sit there doing nothing.  Invest in your program!  

### Side Discussion – 13 Free Science Points?!?

One of the less obvious rewards known to veteran players is that the game provides bonus science when recovering craft.  The first craft to be recovered from an atmospheric flight will net 5 bonus science points, while the first craft recovered from a suborbital flight into space will net 8 bonus science points.  Use that parachute or land that plane earlier rather than later to earn bonus science!  Remember that every 20 science points earned results in a free KCT upgrade point, so each science point is effectively worth 1,000 funds worth of KCT upgrades in addition to its value in unlocking tech nodes.

## Second Milestone Contract – Karman Line

This one is straight forward.  Whether your first launch was a sounding rocket or a plane, you'll now launch the Type 1 sounding rocket that's currently under construction.  Launch this one straight up as well - some of the experiments on this rocket take 10 or more minutes to complete, and so there's value flying the same mission profile again from a science-gathering standpoint.  As with the previous mission, consider adding a backup rocket to the build queue for fastest progress just in case of an engine failure or other mishap.

If your first launch was a plane or a sounding rocket which didn't make it above 100 km, be sure to grab the Sounding Rocket (Low) contract from mission control before launch for some extra funds.   

As before, once this mission is complete, purchase a few more KCT upgrade points, then visit the R&D complex to put additional tech nodes into the research queue.

## Third Milestone Contract – Sub-Orbital Return and Recovery

Now we really start to get into different ways to proceed based on player preference.  Some will choose to build a 0.38 m Type 2 rocket to take advantage of the early bio sample container.  Note that this rocket, being a bit heavier than the Type 1, really needs at least the XASR engine, so hopefully that's the first tech node that you're researching if you're going this route.  Here's a picture of a Type 2 Rocket, including a 0.38 m inline RealChute part and decoupler (configured to enable crossfeed), configured to complete the first suborbital bio sample mission:

![](https://i.imgur.com/yqyuQaG.png)

Others may choose to stick with a modified Type 1 rocket, adding a resized 0.30 m inline parachute and decoupler.  Note that until you have the XASR engine, you may need a bit more "oomph" to launch this slightly heavier rocket to space.  It may be a good idea to use two or more Tiny Tims off the pad, whether firing at the same time or sequentially.  Here's a picture of a modified Type 1 Rocket with a 0.30 m parachute, which can be launched before you have access to any engine upgrades:

![](https://i.imgur.com/dhHKAhL.png)

Still others will take this opportunity to jump up to the much larger Type 3 rocket, using an RD-100 or A-4.  This option will give you more capabilities in terms of flying cameras, larger sounding rocket payloads, and greater downrange distance, all at the cost of being more expensive and slower to build.  Here's a 1.5m Type 3 Rocket with a parachute:

![](https://i.imgur.com/Qgk2D7I.png)


## Fourth Milestone Contract – 3000 km Downrange

Once again, there are multiple routes to go forward.  With recent changes to RP-1, there are now more and varied contracts to complete at this point in a career.  Some players will choose to first fly a few of the bio sample missions or film missions for additional science with a Type 3 rocket, especially if the Post-War Rocketry Testing node isn't unlocked yet.  Others will gain du on newly unlocked engines a bit more cheaply with sounding rocket altitude contracts or downrange launch vehicle development contracts.  Aviation aficionados will be busy unlocking better cockpits so they can start their X-plane program.  And a dwindling minority may still choose to build so-called “deathsticks” consisting of a cockpit on top of a Type 3 rocket, completing the Break the Sound Barrier contract that way.  (While still a somewhat viable if ahistoric option, make sure to watch both heating and the altitude rating of whatever cockpit you're using.  Also include enough parachutes so that your pilot survives the “landing”.)

But whether you jump into it right away or you choose to fly some other contracts first, the 3000 km Downrange contract is the next big one to accomplish.  This will be the most difficult mission to date, and will likely require extensive simulation.  For a two-stage rocket, you need to have Post-War Rocketry Testing unlocked, so you have access to XLR41/RD-101 and XASR engines.  Things will get even easier if you've unlocked the first nodes for materials science (aluminum tanks) and tracking station (lighter procedural avionics).  Total delta-v of the rocket will need to be at least 6,000 m/s.

Here's an example showing one way of constructing a Type 4 rocket which can complete the 3000 km Downrange contract.  This rocket is constructed with the purchase of three science nodes, Post-War Rocketry Testing, Post-War Materials Science, and Early Tracking Systems.  Key parts enabled by the upgrades include the XLR41 engine for the first stage, the XASR engine for the second stage, the first tank upgrade (Tank-Sep-Al and Tank-Sep-Al-HP) for both stages, and the first science core avionics upgrade for a lighter core on the second stage.  The overall appearance looks like this:

![](https://i.imgur.com/aE3S19R.png)

The upper stage is simply a stretched and upgraded variant of the first 0.30 m rocket we designed, but with two tiny separation motors angled to provide both ullage and spin stabilization.  The first stage is a streamlined 1.5 m design, with a procedural avionics part in between the two tanks to allow full control of the first stage.  The streamlining is key, as this rocket has a high TWR and will be going very fast in the lower atmosphere.  Note how large and low the fins are on this rocket; this is necessary to keep it aerodynamically stable with the relatively heavy engine at the bottom when the fuel tanks are empty.  (The original A-4 design included a heavy and unfriendly payload in the nose, which allowed it to have smaller fins and remain aerodynamically stable.)  Also note that the strength of the fins was adjusted from 0.65 down to 0.4 to reduce their mass and gain some additional delta V.  Here's an image in the VAB showing delta V and some other figures:

![](https://i.imgur.com/PHj2RXF.png)  

MechJeb's SmartASS should be used with this rocket.  With the high TWR and associated "spicy" ascent, this design works best by cranking it over 12 degrees (78 degrees above horizontal) immediately after launch, then locking surface prograde after the rocket's vector matches its attitude.  The goal is to be pointed somewhere between 40 and 45 degrees above the horizon when the first stage burns out.  Wait a second or two if desired for the rocket to go above 55 km (where the air is just a bit thinner), then quickly trigger the ullage motors followed by the XASR.  I've managed to get this as far as 3,800 km downrange, so it should be fairly tolerant of slightly suboptimal ascent profiles.  Here's a picture of it after staging as the second stage coasts up to apogee:

![](https://i.imgur.com/aL1gJSG.png)
 
If you're finding it difficult to fly this high TWR design, you can try substituting an RD-101 (which has a longer rated burn time) and increasing the length of the first stage tanks to reduce the initial speed off of the pad.  Note that you'll need to reduce the amount you tip over - I found that 9 degrees worked well with the revised design.  

Also note that this rocket will require spending additional funds in the VAB for tooling the tanks and avionics, and possibly engine unlocks if you haven't already unlocked the XLR41 and XASR.  This is one of the first times in an RP-1 career when you should limit your purchase of KCT points to make sure you have enough funds while designing your rocket in the VAB.  Simply design, tool, and start constructing a few copies of the rocket first, then purchase any desired KCT points afterward.

## When to Accept First Satellite and First Science Satellite Contracts?

Access to these two contracts, and their large fund advances, is one of the main reasons for completing the 3000 km Downrange contract.  (The other reason is all the funds gained from the numerous height and speed milestones you'll complete during the launch.)  The decision about when to accept these first two orbital contracts depends entirely on your experience, play style, and risk tolerance.  Whatever you decide, understand that there's a two-year clock ticking as soon as you accept either of these contracts, and that failure to meet the deadline runs the risk of bankrupting your space program.  It's the biggest decision to date in managing your career.

My own personal rule of thumb is that there are three prerequisites for accepting these contracts.  

First, I must have gathered enough science points to at least start researching all required nodes for the first science satellite.  In other words, the tech tree in the R&D complex should look something like this:

![](https://i.imgur.com/qX1n5Ic.png)

This allows you to focus mostly on accelerating your program rather than being concerned about whether you'll be able to gather enough science to unlock all needed nodes. 

Second, it has to be an appropriate time on the calendar.  My own benchmark outside of a race-to-space competition is the latter half of 1952 or later.  While it is possible for an experienced player to complete the 3000 km Downrange contract and accept the first two orbital contracts before 1951 is over, thereby committing to first orbit sometime in 1953 with a "caveman" rocket, doing so will be a stressful experience with many opportunities for failure.  It's not recommended for those still figuring out RP-1.  

If this is your first or second RP-1 career, consider waiting until 1954 or later to accept these contracts – doing so will give you a bit more latitude to recover from setbacks, while still potentially giving you the satisfaction of beating Sputnik.  Just make sure that you're using the time before accepting the contracts productively, completing other contracts to earn funds, science, rep, and du for your engines.  (This is also an opportunity for you, the player, to gain additional experience in running your program while the stakes are lower.)  With recent changes to RP-1 there's now more to do at this point in your career, so rushing straight towards the first orbital contracts isn't necessarily the best idea any more.

Third, I must have constructed the first Mission Control upgrade.  This upgrade costs just 25,000 funds, and will allow you you to have three contracts accepted simultaneously.  This is a necessity if you want to keep completing other contracts after accepting the First Satellite and First Science Satellite contracts while you wait for necessary technologies to unlock.  Forgo buying a KCT point and put the Mission Control upgrade into the queue sometime in late 1951 so that construction will be completed by the time you need it.  

Invest in your program during this time by purchasing KCT points and unlocking new hardware.  Keep your VAB busy constructing rockets to complete contracts, and use the SPH to fly high performance planes (which is outside the focus of this tutorial), completing the many lucrative speed and altitude records which are available.  However, it's best not to purchase any major facility upgrades at this time, with the exception of the previously mentioned Mission Control upgrade.  

When you do finally pull the trigger and accept the contracts, there are two things you should do.  First, order a 60-ton launch pad from the KCT menu.  While it's possible to get to orbit with a 20-ton rocket if using American engines, things are much easier with the larger pad.  (Many of my first orbital rockets are between 25 and 30 tons.)

Second, use most of your your remaining funds to purchase KCT upgrade points, and pump 3/4 or more of those points into the R&D rate so that you have more points invested in R&D than in the VAB.  While you'll still be flying additional missions to complete contracts while you're waiting for various tech nodes to unlock (which are needed for the First Science Satellite contract), it's critical that you prime the pump and speed up your research rate as soon as possible.  Shoot for a final ratio of twice as many points in R&D as in the VAB when you're done investing your points.  Keeping that relationship somewhere between 2:1 and 1:1 as your career progresses generally works well, although you'll develop your own preferences as you gain more experience.  

### Contract Cooldown Timers

As you're completing various early contracts, both before and after accepting the first satellite contracts, be aware that some of them are on "cooldown timers".  This newer game mechanic slowly increases the payout over time of a particular contract, such as the Difficult Sounding Rocket contracts, then resets it to zero after you complete it, encouraging you to complete different types of contracts rather than spamming the same one over and over again.  If you ignore a particular type of contract long enough, the payout can get quite high.  For example, an Intermediate Sounding Rocket contract might start with a modest payout, but may increase up to two or three times that amount if you ignore it for long enough.  Be sure to check the different contract payouts in Mission Control as you're deciding which contracts to complete.   

### What Now?

Interested in getting to orbit?  Check out the new [Early Orbital Rocket Tutorial!](https://github.com/KSP-RO/RP-0/wiki/Early-Orbital-Rocket-Tutorial)