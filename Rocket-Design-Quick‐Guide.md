**Disclaimer:** the author prefers specifying an extra transfer stage for high-energy missions (i.e. Deep space and GTO missions). This does not guarantee financial efficiency.
# Three Types of Payload You May Want to Put in LEO:
## Another rocket stage (to go to the moon, for example)
Achieving Low Earth Orbit in this category typically requires about 9400 m/s of delta-v on the "rocket side". When transferring a payload to a more energetic orbit, such as a transfer orbit to the moon or another planet, additional delta-v is required (e.g., ~3.2 km/s for the moon, ~8.2 km/s for Neptune). Consequently, launching a small probe to such destinations, particularly in the early to mid-game phase, usually necessitates packing at least a few tonnes (4-12t) of fuel on the payload side.
## Medium Earth Orbit (MEO) satellites (between 2,000 and 35,786 km)
Needs a more Delta-V abundant rocket ranging from 9500 m/s to 11600 m/s. Commercial satellites (except tundra and geostationary) and science satellites usually require a moderate amount of Delta-V to get into the targeted orbit. According to the PVG guide, you either coast or use another upper stage(s) to get there. Usually require ~800 kg of LEO payload for most contract purposes.
## Crewed vessels
Requires no more than 9400 m/s on the "rocket side," making it the lowest energy requirement among them all. Typically, only 200 m/s of Delta-V needs to be packed. Payload ranges from 1.5t (Mercury) to 8t (Soyuz) (excluding Apollo and D-2).
# Actually Building the Rocket

## The Upper Stage
### Dummy payload
Put a Navsat model in VAB. Adjust Nav Payload so that it fits the type of payload mass you want to deliver into LEO. (not using lead because it will cause fairing to be too small) 
### Fairing
Slap a fairing base under your dummy payload. Put fairings on it. (turning 2 pedals of fairing to 3 may help dealing with cliping issues)
### Avionics
Put one on. If Delta-V is needed (prefer smaller LC), use separate Avionics on each stage. If lower tooling and integration cost is preferred (most of the case), use one to control the whole rocket.
### Tanks
If you have Douglas, Spam isogrid. If you don't, use Conventional tanks (mostly) . Balloon tanks are only for transfer stages (payload).
### Engines
Find an upper stage engine (with air-light capability). Basically higher ISP and lighter upper stage is more optimal so choose the most efficient (and non-HP if possible) one you can choose.
### Diameter
If possible, follow tooled diameters. However, if you haven't decided, don't use too long or too fat tanks unless you have weak gimbal (e.g., RD0105) or spin-stabilized stages as this would end up in a higher dry mass (especially on hydrolox and HP stages). After decision, apply the diameter to all parts (fairing, Avionics, and tanks).
### Interstage
You can choose if you want to use shrouds, but some might clip with the fairing structure on the lower stage.  In that case, add truss and move it upwards.  Adjust "Extra height".  Side attach the engine and offset it back to center so less fairing height adjustments would be made.
### Delta-V
Remain under 5000m/s of Delta-V in this phase.
## The Lower Stage(s) 
![Screenshot_20221027-151256_Twitter](https://github.com/user-attachments/assets/90aa2977-b1b3-4f99-bcfe-1a1209986f41)

**Even out the Delta-V packed on each stage.**
### Non-booster design
Try different available engines. Try to use up the full burn time. If Delta-V is not enough, add fuel. If SLT is not enough, add engines. If lower stage have too much deltaV (but total amount of deltaV is still not enough after this whole process, add a stage in between your upper stage and lower stage. Low isp engines(open - cycle hypergols) usually need more staging. Repeat until you are satisfied. 
### Booster design
If you have too little SLT, add moar boosters(or relatively, use a drop mass design) as this would keep Delta-V when mass is reduced. Even an engine dump may be useful!
# Test Out and Fly
See if theres any large amounts of remaining deltaV after a ride with Mechjeb PVG. If yes, remove some fuel on the "uneven" stage (Delta-V in excess compared to other stages) 
Happy rocketing! 