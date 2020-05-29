## Introduction ##
Any vessel in RP-1 needs a control part: a probe or capsule that represents the computers or telemetry units responsible for determining the (space)craft position, velocity and attitude, as well as controlling experiments, staging and action groups, among other functions. 

Additionally, if this control part is avionics-capable, it can directly control the craft, allowing it to change attitude, execute maneuvers, etc.

In RP-1,these functions are, usually, done by a procedural avionics part, which is a flexible procedural part that allows the player to define its capabilities and tweak it to fit the craft being designed. In this tutorial, you will learn: 1) What is possible to do with, and without avionics control; 2) The three types of procedural avionics, and when to use each; 3) Tooling and reuse; 4) Built-in experiments and antennas.

## Control and avionics ##
This distinction between having enough avionics in a craft to control it or not is one of the most important mechanics we will discuss, and one of the main functions of the avionics system. 

The first thing to understand is that not all rockets/spacecraft need to have avionics control. If you have an aerodynamically stable sounding rocket, or a spin-stabilized satellite, it can send telemetry/experiment results back even without avionics control. It will still be able to run experiments and communicate, and you can even send staging as well as basic thrust changing commands (basically, in-game, you can stage, and use z/x to activate and deactivate thrust). 

For anything else, you need to have enough avionics control in the craft to be able to control it. This involves changing attitude, executing maneuvers, using ascent guidance and most MechJeb functions. This mechanics represents the need for computers, actuators and hydraulics systems to be able to control a craft and change its attitude, and in the game is represented in a mass-based system. Basically, the heavier your craft, the more of these components for control you need, and that translates into a higher mass for the avionics. Additionally, as your avionics technology improves, the relationship between avionics mass and controllable mass improves, allowing you to control a craft with higher mass with a lighter avionics package. 

## Avionics types ##
When you right click in a procedural avionics part, you can click in configure avionics, and then choose its tech level and type. There are three types of procedural avionics parts: **Science core**, **Near-Earth** and **Deep-Space**. 

Each one of these gives different capabilities, and has different cost and mass:
### Science core ###
The science core avionics is usually the first avionics type you will use, especially useful early game when you have unguided sounding rockets, and later on unguided spin-stabilized kick stages and probes/satellites. This type provides no avionics control, so it is only useful for unguided rockets/stages/probes. Still, given it is much lighter and consumes much less power than an avionics-capable part of the same tech level, it is incredibly useful early game.

This part is very easy to set and get going: Change its size until the utilization is below 100%. As this part doesn't give avionics control, you don't need to 

## Tooling and reuse ##

## Built-in experiments and antennas ##