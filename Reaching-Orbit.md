## Introduction
This tutorial builds off what you learned in the Getting Started tutorial and will teach you how to design, build, and fly a rocket that will place an artificial satellite in orbit. You must have access to the Early Orbital Rocketry, Early Construction, and Early Avionics nodes and have breached the Karman line (i.e. completed the prior tutorial). This tutorial is focused on building a launch vehicle substantially like the United States's Vanguard LV from the mid 1950s. While it was not a terribly successful LV, the same design principles--a large kerolox first stage, a pressure-fed hypergolic second stage, and a spin-stabilized solid kick motor--were used, and indeed the Vanguard second stage and kick motor themselves were used, on the Thor-Able and Thor-Delta line of LVs, the most-flown, most-successful set of launch vehicles in the United States.

## Marching Orders
First things first: head over to the Mission Control building and accept the First Artificial Satellite contract. Note that it has a hard deadline of two years, so don't accept it unless you meet the conditions in the introduction, above.

## Designing the LV
Now head over to the VAB. We're going to build the the upper stages first and test them, then build the lower stage. The craft will consist of a 20in X-Ray probe, two stages of Baby Sergeant kick motors, an AJ10-powered upper stage, and an X-405 powered lower stage. Having accepted the contract, you'll have more than enough funds to unlock all the parts used. Give it a name you like and let's get to the building!

### Payload and kick motors
Unlock and place a 20in satellite core. This will be our first satellite. Now place 4x Sputnik antennas on it, such that they don't stick out very much, i.e. the whips descend near-vertically. Next unlock and place a Baby Sergeant motor under the satellite. That will be our final kick stage. Next place a procedural decoupler under the Baby Sergeant, then a cubic strut. Finally place 3x Baby Sergeants on the strut and use the offset tool to raise them up. Now fix the staging so first it's the three Baby Sergeants, then the procedural decoupler, then the single Baby Sergeant, then the satellite's own decoupler. Now go to action group mode and set the antennas to activate on group 2. It should look like this when finished.

INSERTPIC

### Upper Stage
Now we're going to build our upper stage. Place a procedural fairing base under the cubic strut and add a single fairing side to it (so the payload can still be seen, but so can the shape of the fairing). Set the base to 0.8m diameter. Now unlock and place an Able/Delta avionics unit under the fairing ring. That will allow us to actually send pitch, yaw, and roll commands. Under that place a procedural tank of 3m length, and set it to 0.8m diameter as well. Now we'll add post-burn control (and roll control during the burn) by adding some attitude jets. Select the 138/223N class jet (the larger one) and place it in 4x symmetry on the bottom face of the tank, with the nozzle pointing clockwise. Now clone it, rotate it so the jet faces counterclockwise, and add again in 4x symmetry. Finally use the offset tool to lower each 4x set down a bit so the nozzle doesn't clip into the tank. It should look like this:

INSERTPIC

With that done, unlock and add an AJ10 engine. Now right-click on the tank and choose Show GUI, and add 9000L of nitrogen (click Add to the right of Nitrogen, then replace the amount with 9000 and click Update). Finally, click on the UDMH/IWFNA autofill button at the top of the GUI to fill the rest of the tank with propellants for your AJ10. Next we'll add some spin motors. Add a pair of inline separation motors on the fairing base, set to fire counterclockwise (so the stage spins clockwise). Then use the offset tool to make sure they're not clipping into either the fairing base or the fairing side. Finally reorganize your staging so that the AJ10 fires first, then the fairings decouple and the spin rockets fire, then the fairing base decouples, and then the 3x Baby Sergeant cluster fires. When done it should look like this. After verification, remove the fairing and re-add in symmetry.

INSERTPIC

### Testing time!
Now that the upper and the kick stages are complete, we should test them. Add some fins in 4x symmetry at the base of the upper stage, add some launch clamps that stage after you ignite the engine (but before anything else), and build the rocket. Configured as shown, you should easily be able to hit 1,000km in apogee, so select a Sounding Rocket (Medium) contract to help pay for the testing. Continue these tests until your AJ10 is fairly reliable (if using TestFlight) and you're comfortable with the staging process, including the spinup.