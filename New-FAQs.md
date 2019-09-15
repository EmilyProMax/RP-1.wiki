# Why is it so dark?
Because it's night. You can warp a few hours ahead to the next morning.

# How do I hide all non-RO/RP0 parts?
Create a pair of folders in /GameData called NoNonRP0 and NoNonRO and then restart KSP. There are hooks in the RP0 ModuleManager config that will see that directory and hide those parts in career mode.

# Why is my tiny rocket so expensive and take so long to build?
You probably didn't [tool your parts](https://github.com/KSP-RO/RP-0/wiki/What-is-tooling%3F). Also, your VAB starts off with a low build rate, but luckily [you can upgrade it](https://github.com/KSP-RO/RP-0/wiki/RP-1-v1.1-Upgrading-the-VAB-and-R&D-Complex-with-KCT-Upgrade-Points).

# Why is unlocking these parts so expensive?
Entry costs are paid to unlock items for use in the VAB. Entry costs are modified by other items, for example, if you unlock a procedural Tank I, Tank II will be cheaper. This is true for many parts, especially for engines that were historically used together. Unlocking the RD108 will make the RD107 far far cheaper (180,000 funds down to 10,000), and vice-versa. Unlocking the LR-89 will make the LR-105 free. Sometimes, there is shared technology between multiple parts. the Nike, GCRC, and Castor solid rocket boosters all share an entry cost modifier for being hollow solid motors. Unlocking any one of those reduces the cost of the others.

The Entry Cost Modifiers (ECMs) are not currently displayed anywhere in game. We are working on trying to display this. They can be viewed in the code [here](https://github.com/KSP-RO/RP-0/blob/master/GameData/RP-0/Tree/ECM-Engines.cfg).

# How do I recover a plane so I can fly it again?
Use the KCT menu in the sidebar in flight mode. Under "SPH" there should be a big recover button. You can do the same thing for unlaunched rockets (for example, if you had an ignition failure and need to roll back and out again) to recover them to the VAB.

# I recovered my plane but it says it's too big to fly again?
Sometimes this happens when using parachutes. Use the edit function of KCT (in the * menu next to that vehicle) and press "B" to move it back down. If your plane's pointing up, rotate it back to horizontal. Make sure to extend your landing gear if they're closed!

# Why does KCT edit say I've made expensive changes when I haven't touched anything?
You have untooled parts on your vehicle; you can use the RP-1 menu in the VAB/SPH to check what they are. Tooling all parts will make sure that a 0% edited vehicle is considered 0% edited. This is not intended behavior, and fixing this is on the to-do list.

# How do I complete the 3000 km downrange contract?
You need about 6000 m/s dV to complete this one. You can manually fly it (remember, 45 degrees is the optimal trajectory for range on a flat plane, around 40-30 is better when considering the curvature of the earth), use Mechjeb's classic (not PVG) ascent control, or use a spin-stabilized unguided gravity turn. Because it does not require heavy avionics, the latter is often preferred. _Slightly_ angle your fins to give your rocket spin. Too much and it'll spin itself apart or horizontal--recall that long, thin spinning things like to become short, wide spinning things. Then, angle your rocket 2-4 degrees on the pad; there are several mods that can help you get this angle right. The heavier and larger your rocket, the more you'll need to tilt it. If you do this right, a humble RD101+Aerobee XASR two-stage [bumper](https://en.wikipedia.org/wiki/RTV-G-4_Bumper) can reach around 3300 km downrange.

# How do I see how far downrange I am without accepting the contract?
Open the Mechjeb menu in flight and turn on the Flight Recorder window--it'll say in there.