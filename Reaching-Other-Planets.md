## Necessary Tech
Interplanetary distances are far bigger (orders of magnitude) than those in LEO (low earth orbit) or Moon. Surprisingly for inner planets like Venus or Mars you'll need not much more dV than to reach the moon. Obviously you need respectively bigger LV(Launch vehicle - rocket) capable of putting your ejection module (part of the craft that puts you into trajectory of the target body) and payload to LEO.
Short checklist to reach nearest planets : 
* Interplanetary communications 
* deep space avionics. 
* LV capable of 3+ t to LEO or more depending on your payload. (150t plus)
It is important to make your payload (probe) as light as possible and to use as efficient engines (ISP, and propellant densities) for last stages as possible to minimize your payload mass. It is good to have some capability to make middle course trajectory corrections (RCS is usually enough).

## Communications
See the __[RealAntennas Wiki](https://github.com/DRVeyl/RealAntennas/wiki)__ for help with planning. Make sure to use the highest communications tech level available and upgrade your tracking station if you can. It is not only enough to have a connection though, 1bit/s connection is rather incapable of relaying substantial experiment data. Make sure to have proper bandwidth and power generation capacity to actually transfer experiments data back to Earth.

![obraz](https://user-images.githubusercontent.com/38114978/192980896-b9e3afa8-42fe-4926-8ee8-6322aa268b4b.png)

Open communications menu on your antenna. You can adjust your tech level and transmit power here.(avionics have built in antenna but they are really bad though so it is better to disable them if not used). Clicking on Antenna planning will show interface that shows how particular setup will behave in selected scenario.

![obraz](https://user-images.githubusercontent.com/38114978/192982069-bfdbeef1-0806-46e3-9c4b-492d161f6056.png)

You need to select your vessel antenna that you plan to use, then on the "Peer" list select either ground station (different ground stations have different capabilities) or by clicking on "GroundStation" button you'll have options to choose another vehicle antenna (for relay checking purposes).
Then you should specify the distance between antennas. There is preset of prepared distances listed ans bodies in middle section. Selecting one of them will give you min and max distance values on the bottom part. It is important to select proper distance to evaluate ow your comms will work when you arrive.
On the bottom you have summary window. You see parameters of selected antennas, then distances you selected (you can alter them if you wish), and finally summary of antenna connectivity and bandwidth available at specified distance. 
Click "Plan!" button to see results. If there is "(No Connection)" in orange font then you don;t have connection at specified distance. You might notice that no connection also appears when you have one sided communications (craft is capable of receiving data but not able to send anything back for example) in that case you'll not be able to control your craft or send data back. Increasing power of transmitter or using antenna with bigger gain might help in that case. 

## Power generation
Your probes need to have some source of power to function. Mercury, Venus and Earth are relatively short from the Sun and solar power is somewhat cheap (in weight) for what you get. Mars starts to show decreased power production, and vetting to dwarf planets and Jupiter builds challenge for solar powered crafts, though it is not impossible to do so. Most deep spade probes use RTG to power the craft. 
* make sure you have enough power when you reach your target
* use kerbalism window (bottom right in VAB when you have statistics for your probe - look at energy consumption and select target body if using solar)
* adjust for transit times (might be long time) so your power source works effectively when you reach the target.
 
![obraz](https://user-images.githubusercontent.com/38114978/192979480-b39ff754-6d9a-4a1a-b495-d189dc01f524.png)

Highlighted menu shows kerbalism window. Top bar has three settings on top - left is body- in this example Earth, you can select your target body, middle icon resembles solar exposure, and right option allows you to check on target states (different orbits or landed) Mouse over on particular figures will give you short report what consumes / produces particular resource.
**Make sure you detach your payload from a rocket when you check power usage requirement, otherwise it will be calculated for whole vehicle!**

## Using Transfer Window Planner
Transfer window planner helps with selecting proper time and launch from your home body so that final orbit trajectory is going to intersect target body at some point. 

![obraz](https://user-images.githubusercontent.com/38114978/192984950-ad4989b6-d471-4a45-82a3-f6e8ff6495aa.png)


## Making the Transfer With Principia
TBD

## Making the Transfer Without Principia
TBD

## Landing on Venus and Mars
### Heat Shields
Venus will need a lunar-rated heat shield, unless you slow down into an orbit first, but Mars can do fine with an LEO-rated heat shield.
### Parachutes
RealChute can be programmed to do calculations for other planets. Note that standard parachutes will be melted on Venus, so you'll have to use Kevlar and open them fairly low, but the thick atmosphere makes slowing down easy. You may not even need parachutes. On Mars, parachutes can be quite useful, but, like in real life, they won't be able to slow your craft all the way to a soft landing. Kevlar may be the material to go with here as well. There are some small throttlable engines you can use, or you can use an engine with an RCS config. If you're very skilled, you can even use a skycrane for style points, though you may run into bugs with the cable.