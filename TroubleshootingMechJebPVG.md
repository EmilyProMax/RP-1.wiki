# Primer Vector Guidance

FIXME: blather some words about what it is as an intro.

# Vacuum Guidance and Pitch Start / Pitch Rate Tuning

PVG is inherently limited because the math that it does does not know about the atmosphere and does not know about the surface of the Earth.  It will happily find solutions which will be aerodynamically unstable, will overheat your rocket, or will send it through the surface of the Earth because those trajectories are "optimal solutions" as far as it is concerned.

That means that it is up to the human user to get the rocket out of the atmosphere to begin with.  Which means that you must build up some skill at taking the TWR of your first stage along with how "lofted" your target conditions are and determine what to set for Pitch Start and Pitch Rate.  The best way to analyze the rocket is to do a launch, and to look at the graphs for Q, AoA and Pitch on the MechJeb flight recorder window.

To set this up, you should open the flight recorder window and ensure that "Time" is displayed in the upper left and not "Downrange" (using "Downrange" distance compresses all the interesting bits and makes it more difficult to interpret).  Select the Q, AoA and Pitch graphs, and you should see graphs similar to the ones below.  If you do a due-east launch and see a flat line for the AoA graph, it is likely that your rocket does not have the pitch axis aligned correctly and either use the AoS (angle of sideslip) graph, or else use the roll control in the ascent guidance and adjust by 90 degrees, or adjust your command pod by 90 degrees in the VAB.

![PVG launch good](https://cdn.discordapp.com/attachments/485125363253641228/644725380997185546/PVG_launch_good.png)

![PVG launch overloft](https://cdn.discordapp.com/attachments/485125363253641228/644725416539586605/PVG_launch_overloft.png)

![PVG launch flat](https://cdn.discordapp.com/attachments/485125363253641228/644725444817715223/PVG_launch_flat.png)