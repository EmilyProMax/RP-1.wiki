# Primer Vector Guidance

FIXME: blather some words about what it is as an intro.


### Table of Contents
**1. [Pitch Program Tuning](#pitch-program-tuning)**
* [Overlofted Launch](#overlofted-launch)
* [Overpitched Launch](#overpitched-launch)
* [Optimal Launch](#optimal-launch)

**2. Diagnosing Rocket Design Issues**
* Insufficient Avionics
* Insufficient Gimbal Authority
* Difficulty of Short Burn Times
* [Coasts, Target Conditions and Booster ∆v](#coasts)

**3. When To Press The "Do Not Press" Button**

**4. Other Issues**
* Why is my throttle cut after I turn PVG off?

## Pitch Program Tuning

PVG is inherently limited because the math that it does does not know about the atmosphere and does not know about the surface of the Earth.  It will happily find solutions which will be aerodynamically unstable, will overheat your rocket, or will send it through the surface of the Earth because those trajectories are "optimal solutions" as far as it is concerned.

That means that it is up to the human user to get the rocket out of the atmosphere to begin with.  Which means that you must build up some skill at taking the TWR of your first stage along with how "lofted" your target conditions are and determine what to set for Pitch Start and Pitch Rate.  The best way to analyze the rocket is to do a launch, and to look at the graphs for Q, AoA and Pitch on the MechJeb flight recorder window.

To set this up, you should open the flight recorder window and ensure that "Time" is displayed in the upper left and not "Downrange" (using "Downrange" distance compresses all the interesting bits and makes it more difficult to interpret).  Select the Q, AoA and Pitch graphs, and you should see graphs similar to the ones below.  If you do a due-east launch and see a flat line for the AoA graph, it is likely that your rocket does not have the pitch axis aligned correctly and either use the AoS (angle of sideslip) graph, or else use the roll control in the ascent guidance and adjust by 90 degrees, or adjust your command pod by 90 degrees in the VAB.

### Overlofted Launch
![PVG launch overloft](https://cdn.discordapp.com/attachments/485125363253641228/644725416539586605/PVG_launch_overloft.png)

This is a launch which is "overlofted" and has pitched over too slowly.  By the time PVG is transitioning to vacuum guidance as it comes out of Max Q it has to pitch down aggressively.  You can see the steep transition between 90-95% of MaxQ until the Q-alpha limiter kicks in.  Eventually dynamic pressure drops enough that the Q-alpha limiter is no longer kicking in and guidance becomes equal to vacuum guidance and the purple AoA line becomes a smooth parabola again.

In order to fix this problem one should decrease the Pitch Rate, generally in increments of 0.1 deg/sec, down to a minimum of 0.1 deg/sec.  If the rocket has such a low TWR and/or the target conditions are high enough that 0.1 deg/sec is still overlofting the rocket, then I typically bump up the Pitch Start to 75 m/s or 100 m/s and back the Pitch Rate off to 0.5 deg/sec again and start over with tuning the Pitch Rate.  For most rockets I leave the Pitch Rate set at 50 m/s however.

### Overpitched Launch
![PVG launch flat](https://cdn.discordapp.com/attachments/485125363253641228/644725444817715223/PVG_launch_flat.png)

This is a launch which is too aggressively pitched over.  Before the rocket hits max Q the rocket has pitched over so aggressively that it has already "met" the vacuum guidance prediction.  This rocket is at a risk of flying a too steep trajectory and overheating or breaking up due to aerodynamic stresses or simply not being able to escape the atmosphere and having aerodynamic constraints pull the trajectory back down to Earth.  In order to attempt to save the launch, PVG shifts to vacuum guidance early, subject to the Q-alpha constraint to not flip the rocket.  This is what is shown by the purple line deviating from zero before max Q.  This is not an extreme example and rockets may deviate even sooner -- which will typically result in failure due to aerodynamic stress or heating.  To attempt to save such a rocket launch Q-alpha can be increased to 4000 or so, but that risks the rocket flipping.

To adjust this, simply increase the Pitch Rate.  Sometimes the Pitch rate may need to be increase to over 2 degrees/sec for particularly high TWR rockets in the early game and/or Soviet path.


### Optimal Launch
![PVG launch good](https://cdn.discordapp.com/attachments/485125363253641228/644725380997185546/PVG_launch_good.png)

This is a near-optimal launch.  The pitch program is composed of a vertical rise until the Pitch Start speed (of 50 m/s) is met, which is followed by a pitchover maneuver based on the Pitch Rate setting (this is the downwards bump in the purple AoA line)  Very quickly surface velocity of the rocket will "catch up" with this fixed rate Pitch Rate, once it does the manual Pitch rate is no longer followed and the rocket follows a zero Angle-of-Attack gravity turn through max Q (the flat purple AoA line through Max Q, and the slight "knee" in the pitch graph).

Once MaxQ has dropped to 95% of its maximum then the guidance shifts to the PVG vacuum guidance.  This is done somewhat gradually by applying a linear scaling as Q drops from 95% to 90% of its maximum (so that the pitch command is gradually introduced) and then subjecting the command to the Q-alpha limitation to constrain the pitch command so as not to flip the rocket, and to gradually allow the vacuum guidance to take over as the dynamic pressure drops.

On this launch the Q-alpha limiter is actually not being activated at all and the purple line for AoA forms a near perfect smooth parabola.  On some launches the Q-alpha limiter may kick in and take a small "bite" out of the upper left of the parabola -- this is likely not worth worrying about.