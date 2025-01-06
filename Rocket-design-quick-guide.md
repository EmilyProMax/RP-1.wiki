**Disclaimer:**the writer prefer specifying a extra transfer stage for high-energy missions(i.e. Deep space and GTO missions). This does not guarantee financial efficiency.
# Types of payload you'll want in LEO
This will get you what payload mass and Delta-V your rocket would need.
## Another Rocket stage
Only needs at most ~9400m/s to LEO on the "rocket side" . Usually for transfering payload to another energetic orbit(a transfer orbit to another planet for example), the Delta-V requirements usually exceeds 3000 m/s. 
Therefore, at least a few tonnes(4-12t) of fuel would be packed for launching a small probe to somewhere in early-mid game. 
## MEO satelites
Needs a more Delta-V abundant rocket ranging from 9500m/s to 11600m/s.Commercial satelites(except tundra and geostationary) and science satilites usually require a moderate amount of Delta-V to get into the targeted orbit. According to the PVG guide, you either Coast or use upper stage(s) to get there. Usually require ~800kg of LEO payload for most contract purposes. 
## Crewed vessels
Requires not more than 9400m/s on the "rocket side" . This requires the lowest energy among them all. Usually only 200m/s of Delta-V need to be packed. Ranges from 1.5t(Mercury) to 8t(Soyuz)(Apollo and D-2 excluded).
# Actually building the rocket
## Dummy payload
Put a Navsat model in VAB. Adjust Nav Payload so that it fits the type of payload mass you want to deliver into LEO. (not using lead because it will cause fairing to be too small) 
## Fairing
Slap a fairing base under your dummy payload. Put fairings on it. (turning 2 pedals of fairing to 3 may help dealing with cliping issues)
## Avionics
Put one on. If Delta-V is needed(prefer smaller LC), use separate Avionics on each stage. If lower tooling and integration cost is preferred (most of the case), use one to control the whole rocket.
## Tanks
If you have Douglas, Spam isogrid. If you don't, use Conventional tanks(mostly) . Balloon tanks are only for transfer stages(payload).
## Engines
Find an upper stage engine (with air-light capability). Basicly higher Isp and lighter upper stage is more optimal so choose the most efficient (and non-HP if possible) one you can choose.
## Diameter
If possible, follow tooled diameters. However, if you haven't decided, don't use too long or too fat tanks  unless you have weak gimbal(RD0105) or spin-stabilized stages as this would end up in a higher dry mass(especially on hydrolox and HP stages). After decision, apply the diameter to all parts(fairing, Avionics, and tanks. 
## Interstage
You can choose if you want to use shrouds, but some might clip with the fairing structure on the lower stage.
### Solution
Add truss and move it upwards.
Adjust "Extra height".
Side attach the engine and offset it back to center so less fairing height adjustments would be made.
** If you get more than 5000m/s of Delta-V in this phase, it would be quite suboptimal! **
## The lower stage(s) 
![Screenshot_20221027-151256_Twitter](https://github.com/user-attachments/assets/90aa2977-b1b3-4f99-bcfe-1a1209986f41)
 ** Even out the Delta-V packed on each stage.  **
### Non-booster design
Try different available engines. Try to use up the full burn time. If Delta-V is not enough, add fuel. If SLT is not enough, add engines. If lower stage have too much deltaV (but total amount of deltaV is still not enough after this whole process, add a stage in between your upper stage and lower stage. Repeat until you are satisfied. 
### Booster design
If you have too little SLT, add moar boosters. Even an engine dump may be useful. 
# Test and fly out
See if theres any large amounts of remaining deltaV after a ride with Mechjeb PVG. If yes, remove some fuel on the "uneven" stage(Delta-V in excess compared to other stages) 
Happy rocketing! 
