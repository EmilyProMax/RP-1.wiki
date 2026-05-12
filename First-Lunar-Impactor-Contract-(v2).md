_Written for RP-1 v4.3.0.0_

> [!IMPORTANT]
> This guide will use two mods not included with RP-1 Express Install: Principia, and Target Intercept Planner (TIP). The usage of these mods will be explained later in this guide, but if you do not have these mods installed, some of the steps in this guide will be significantly different.
>
> This is not meant to encourage you to use these mods. Principia in particular drastically alters gameplay by adding n-body gravity, so updating to it in the middle of a save is inadvisable. You can replace Lunar Transfer Planner (LTP) with TIP without worry, however.

# Introduction

After completing the "First Scientific Satellite" contract in either of the "Early Satellites" programs, the "Early Lunar Probes" program will become available. The first two contracts are "First Lunar Impactor" and "Lunar Flyby (Uncrewed)".

<img alt="TODO" src="https://github.com/user-attachments/assets/ca543b0c-aa61-4393-95e1-d9c0227613e0" />

<img alt="TODO" src="https://github.com/user-attachments/assets/9d7c779b-0b15-4961-a0ed-70b7204f6867" />

You can easily complete both of these contracts in the same flight, which is what this guide will do. To do this, we need to meet the following criteria:
* Impact the Moon (obviously)
* Have electric charge at the time of impact
* Have a antenna connection to ground control in High Moon Space

# Setting Up

Before we start designing our impactor, we need to do some work.

First of all, we MUST get "Lunar-Range Communications" if we want any hope of sending science back home from the moon. That's this node:

<img alt="TODO" src="https://github.com/user-attachments/assets/096eaeeb-364b-4c0e-99c7-396e2faefeb7" />

We must _manually_ buy "Comms Tech Level 1", which we will be using.

<img alt="TODO" src="https://github.com/user-attachments/assets/d4d4a7a5-8cc9-4bbc-a621-873277318994" />

In real-life, the first lunar impactor (Luna 2) came about in 1959, which may or may not be a little earlier than when you would take this program in your playthrough. However, this guide will use 1959 tech, to provide a reasonable lowest-common-denominator as well as to maintain historical accuracy.

<img alt="TODO" src="https://github.com/user-attachments/assets/72ca2647-27dc-40c9-9ce3-66c42bd9e1cb" />

Once all of that is done, let's move onto the KSC. If you haven't done so already, upgrade _both_ the Mission Control and Tracking Station buildings. We need to do this if we want to be able to perform orbital maneuvers properly. The Tracking Station upgrade also lets us use the "Comms Tech Level 1" upgrade we purchased, and it gives us a nice boost to our communications range too.

<img alt="TODO" src="https://github.com/user-attachments/assets/b7bf16ed-7265-4692-abe4-eaaac8bcae0e" />

<img alt="TODO" src="https://github.com/user-attachments/assets/04931455-9657-4c5d-82b9-b52695ca9979" />

You can simulate your craft before these finish constructing, but you'll have to timewarp on the pad to after they finish constructing. This guide will assume they've already been constructed.

Once all of these have been completed, we can now design our lunar impactor.

# Designing the Impactor

We'll start by designing the impactor portion, then later add the rocket that will get the impactor to LEO.

First, place an avionics core. We'll make this a Near-Earth core. We'll adjust the battery capacity and controllable mass later.

<img alt="TODO" src="https://github.com/user-attachments/assets/e6727b26-1dfd-43d5-901b-1f3a2ee67d6a" />

Now, let's add a second avionic core on top of this. Make this a Science core. We can get rid of the battery on it. Let's also make it as small as possible. This will make more sense later.

<img alt="TODO" src="https://github.com/user-attachments/assets/27b4447a-25d6-489f-aa4d-512c10aba695" />

On top, let's add a "Communotron 16" antenna. This will be the main antenna we will use.

<img alt="TODO" src="https://github.com/user-attachments/assets/df9c521a-9b5f-4c64-9870-58e40c886a7d" />

## Configuring the Antenna

RP-1 uses the RealAntennas mod, which makes antennas and communications significantly more complex. This section will serve as a practical example of how to use antennas in a situation where tinkering with antenna settings is mandatory.

First, let's start by explaining each of the settings in the antenna's PAW.

* Transmit Power (dBm): This is the main setting you'll adjust. It controls how much power the antenna uses when transmitting at full bandwidth. Increasing this will increase the antenna's range, but also increases the antenna's active power consumption. **We want to set this as low as possible while maintaining an acceptable bandwidth.**
* Tech Level: This should be 1, and the text should be white and not orange. If the text is orange at 1, then that means you didn't purchase the upgrade in R&D.
* RF Band: This controls the radio frequency the antenna uses. At low frequency (VHF) we get worse bandwidth, and DSN stations will have reduced range, but smaller ground stations and inter-vessel communications will have better range. At higher frequencies (UHF) we get better bandwidth and longer DSN range, but worse connections with smaller ground stations and inter-vessel communications. We are going to use this antenna to transmit science from the moon, so we want to use UHF.
* Active Transmission Time: This simulates the percentage of the antenna's max bandwidth you're actually using. For example, at 50%, things like the Kerbalism window's electric charge duration estimate will use only half of the antenna's active power. This has no effect outside the VAB.

Now, let's open the Antenna Planning window. This is how we'll figure out what our antenna's bandwidth is, and it will be a vital tool for optimizing our antenna. It should look like this:

<img alt="TODO" src="https://github.com/user-attachments/assets/d79b07cf-ac15-4f81-80ea-7e2f17ce0c7d" />

We want to make sure the following settings are set:
* "Ground Station (Planning) TechLevel" should be set to 1. If it isn't, adjust the slider until it is then click "Apply".
* "Ground Station Sort Order" should be "RxGain" and "Desc.".
* Click the Communotron 16 entry in the left list.
* Click one of the "UHF 50 dBm" stations on the right (it doesn't matter which).
* Click "Moon" in the "Remote Body Presets" section.