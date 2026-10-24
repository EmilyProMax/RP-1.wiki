**THIS TUTORIAL IS WIP**

[Previous Chapter](https://github.com/KSP-RO/RP-1/wiki/Upgrading-Sounding-Rockets) -- [Main Page](https://github.com/KSP-RO/RP-1/wiki/Early-Career-Tutorial) -- [Next Chapter](https://github.com/KSP-RO/RP-1/wiki/In%E2%80%90Space-Ignition-Milestone)

# Introduction
The Demonstrate Attitude Control In Space contract will be your space program's first foray into orbital flight, and is a major milestone in your career. Designing this rocket will require knowledge of vacuum attitude control design and is a first step towards designing orbital rockets of your own! The rocket, tech-wise, is slightly more technologically advanced than the previous chapter's sounding rocket, but it's mainly a design challenge. Hopefully you have completed some contracts, passed some time, and gained resources while you're waiting for technology to research; it's never good to have too much idle time. You should almost always be building a rocket or completing a contract or at least gaining science; staff aren't there to twiddle their thumbs, after all! And if you didn't, that's okay too; playing optimally is nice, but having fun is more important.

## Contents

* 1: [Contract Requirements](#1-contract-requirements)
* 2: [Creating The Upper Stage](#2-creating-the-upper-stage)
* 3: [Creating The Lower Stage](#3-creating-the-lower-stage)
* 4: [Running A Sim](#4-running-a-sim)
* 5: [Completing The Contract](#5-completing-the-contract)
* 6: [The Next Step](#6-the-next-step)

## 1: Contract Requirements

<img width="659" height="1090" alt="image" src="https://github.com/user-attachments/assets/e54ed7d7-04be-48d4-ba49-dde4b68280ea" />

The requirements for this contract are fairly complex. There are four main concerns:
1. Do not lose control at any point throughout the flight. You must always have sufficient avionics control tonnage active.
2. You may not perform any sort of burn whilst in space. This will render the contract uncompleteable.
3. You must have attitude control in space and hold three different attitudes for twenty seconds each.
4. At the end of the flight you must have gone at least 800km downrange.

In order to achieve these objectives with a sensible rocket, the Post-War Rocketry Testing and Post-War Materials Science tech nodes are required:
<img width="344" height="685" alt="image" src="https://github.com/user-attachments/assets/f6077c31-81e2-4cd1-ac3e-37ca94af87e2" />


## 2: Creating The Upper Stage

For our upper stage your main concern is ascent aerodynamics and achieving attitude control in space.

Start by configuring your avionics similar to this:
<img width="1192" height="1070" alt="image" src="https://github.com/user-attachments/assets/35455ca8-30dd-4136-85c3-010d3aeb1531" />
This configuration ensures we have enough control tonnage for our rocket and enough battery to not run out of power during the flight.

Next we need to achieve attitude control. This is where RCS comes in. Go into the Command & Control tab, and pick this RCS block: 
<img width="457" height="765" alt="image" src="https://github.com/user-attachments/assets/bbce4249-1a98-43f8-b6af-d0f7accf90e6" />

We will also pick up a Hollow Interstage from the Coupling category as well as Another Modular Radial Tank from the Fuel Tanks category.
Attach the Hollow Interstage to the bottom of the avionics unit, enable crossfeed on it, stick four RCS blocks on it with radial symmetry, and stick four Another Modular Tanks inside of it, also with radial symmetry. Configure the RCS Blocks to use Helium, switch the tanks to HP Al Fuselage, and fill them with Helium. Where neccessary use the Move tool (Hotkey 2) to move everything into the right position. The finished interstage should look something like this:
<img width="1920" height="751" alt="image" src="https://github.com/user-attachments/assets/02c4ac9b-0059-4213-bdb6-a47ddac21754" />


## 3: Creating The Lower Stage

Creating the lower stage is not very complex. Attach a Modular Tank to the bottom of your interstage, give it the Shroud (XL) mount, attach an RD-100 inside the shroud and move it up with the Move tool until the HTP tanks at the top of the model are nestled inside the Modular Tank and the combustion chamber is still inside the mount: 
<img width="238" height="337" alt="image" src="https://github.com/user-attachments/assets/8c6144ce-7e30-469e-9c7f-f30b42d74462" />

Finally, add some fins to increase aerodynamic stability. Your finished rocket, staging and Delta-V stats should look like this:
<img width="2612" height="1131" alt="image" src="https://github.com/user-attachments/assets/2eb840bf-acde-4538-b3f5-9a3873755a84" />


## 4: Running A Sim

Now that the rocket is designed, we're ready to simulate. Flying the ascent to space manually is not required. Just configure MechJeb's Ascent Guidance with the Classic Ascent Profile and the following Ascent Path Editor settings:

<img width="756" height="851" alt="image" src="https://github.com/user-attachments/assets/9e74be89-c98a-48be-a545-1a51fbf04ff3" />
Stop Autostaging at stage #1 is particularly important here, so we don't accidentally decouple from the first stage until we are ready to engage in the attitude control exercises.

Once you're ready for liftoff, click Engage autopilot in the Ascent Guidance UI and hit spacebar. 
Once your engine burns out, hit Disengage autopilot in the Ascent Guidance UI, throttle down all the way to zero, and wait until you reach 100km of altitude. The rocket may tumble whilst ascending to space. This is not a problem.
<img width="2269" height="1294" alt="image" src="https://github.com/user-attachments/assets/02767f7b-0e30-4301-affd-bb4a08c041d2" />

Once you're above 100km, the atmosphere has lost most of its grip on you. Stage to decouple from the first stage and enable your RCS.
Additionally, open the Surface Info and Smart A.S.S. MechJeb menus. These will be of great assistance in achieving the attitudes required by the contract.

The first attitude the contract needs you to hold is a pitch of zero degrees, a heading of 90 degrees, and a roll of zero degrees:
<img width="278" height="451" alt="image" src="https://github.com/user-attachments/assets/d55dff3d-32c9-4076-b143-eaf2d49b63d9" />

To achieve this, go to the SURF tab in Smart A.S.S., Select the SURF button in the SURF tab, and set HDG (Heading) to 90, PIT (Pitch) to 0, and ROL (Roll) to 0. Make sure to tick the box on ROL, as it defaults to off. Once you've configured the attitude, click EXECUTE.
<img width="211" height="307" alt="image" src="https://github.com/user-attachments/assets/ae79dd9e-b7b8-4c17-8987-f8b0ce2dd2ce" />

You should now be seeing your RCS fire and the upper stage orient to the required attitude.
<img width="3020" height="1290" alt="image" src="https://github.com/user-attachments/assets/5ca8e482-fb15-4634-a011-c2418edd0852" />

Pay attention to the 20 second timer in the Contracts window. Once it completes, read the new required attitude in the Contracts window. Enter HDG 0, PIT 0, and ROL 0 into Smart A.S.S. and hit EXECUTE again. You will now be yawing left and end up pointing north. Once you've held this attitude for 20 seconds, read the final attitude from the Contracts, enter it into Smart A.S.S., and hit EXECUTE. You will end up pointing south with a 45 degree pitch.
<img width="3025" height="1295" alt="image" src="https://github.com/user-attachments/assets/e0fd8db7-d21b-443a-abe5-15afd14634cd" />

Now all that's left is to look at the Downrange distance readout whilst we wait for it to hit 800km.

If everything went as intended, your final downrange distance will be approximately 820 km, as seen in the Mechjeb Ascent Stats window. You can also see that the contract has completed in the Contracts window. You are now ready to build and fly the actual mission.
<img width="3024" height="1292" alt="image" src="https://github.com/user-attachments/assets/d65383a9-80b7-41dc-90ac-0b1ddf52ab6a" />


## 5: Completing The Contract

If you've not built an LC in the 15t weight class before, do so now. Hit the New LC button in the Integration Info window, and configure the LC for your rocket. 
<img width="597" height="574" alt="image" src="https://github.com/user-attachments/assets/254de34b-52f5-4879-9a82-5b63bd6613ac" />

If you have built a similarly sized LC already, select this LC in the Integration Info window, click the Modify button in the Integration Info window, and then click the Modify button in the Modify Launch Complex window. This will configure the LC to be able to build and launch your new design.
<img width="588" height="541" alt="image" src="https://github.com/user-attachments/assets/87b75ba1-4ede-4c72-a031-f9e65bda364e" />

Building or modifying the LC takes time. Modifying is faster than building new, but both need to be planned for. A good time to perform build or modify the LC is whilst the technology required for your rocket is still researching.

## 6: The Next Step

The next contracts after this are the In-Space Ignition Milestone and the First Advanced Biological Suborbital Experiment contract. The first one is the In-Space Attitude Control contracts, which includes similar attitude control exercised, but also a 2500 m/s burn after the attitude portion. This contract will be covered in the next tutorial, as it is a decent step up in required capabilities. The First Advanced Biological Suborbital Experiment contract is fairly easy; just go really fast with an advanced biological capsule and some sounding payload. As this is fairly easy we won't be covering it in the tutorial.

So, congrats! You have just made your first step toward orbital rocketry. This is one of the first difficult contracts you will complete, and has hopefully prepared you for in-space maneuvers. The next chapter will cover how to build a two stage rocket and perform an unguided in-space burn.

[Previous Chapter](https://github.com/KSP-RO/RP-1/wiki/Upgrading-Sounding-Rockets) -- [Main Page](https://github.com/KSP-RO/RP-1/wiki/Early-Career-Tutorial) -- [Next Chapter](https://github.com/KSP-RO/RP-1/wiki/In%E2%80%90Space-Ignition-Milestone)