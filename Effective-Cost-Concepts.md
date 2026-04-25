# Effective Cost Concepts

> [!IMPORTANT]
> This article is primarily aimed at players well into or past their first career who have some experience designing launch vehicles and want to know how the costs associated with a launch are calculated. Most of the information presented will not be useful for a first-time player.

## Effective Cost Modifiers

Every part has a tag list, which are attributes of the part that make it costlier to integrate. These modifiers are used to compute the **Effective Cost** of a part, which is the purchase cost multiplied by all cost modifiers.

For example, consider the XLR41:

<img width="556" height="357" alt="image" src="https://github.com/user-attachments/assets/c52dd08e-2bc0-41f2-9187-91f87b7ede7d" />

It costs 330f to purchase, and has two tags, due to being a turbopumped engine with cryogenic propellants. These combine for a total effective cost of 330 * 1.1 * 4 = 1452.

Pump-fed engines (4x) and avionics (3x) have the highest effective-cost multipliers, and are present on most orbital launch vehicles. They are therefore usually the highest cost-contributors for an uncrewed craft. 

> [!TIP]
> While pressure-fed engines are generally less performant than pump-fed engines, they are significantly cheaper to integrate (1.75x v. 4x). Solids are even cheaper (1.05x). If you don't need the performance of a pump-fed engine, consider using a pressure-fed engine or solid to save money.

Human-rating a craft adds a 1.25x multiplier to global costs, and capsules are also just expensive to begin with. This usually makes the crew capsule a significant cost-contributor for a crewed craft.

Any part that has a high purchase cost will also contribute that same amount to effective cost. This mainly applies to solar panels and the adjustable heatshield, both of which can be deceptively expensive.

Fuels/resources also have an effective-cost modifier, which is usually insignificant since resources are usually not a significant portion of a rocket's cost. These modifiers are not visible in-game, but can be found in the [source code](https://github.com/KSP-RO/RP-1/blob/master/GameData/RP-1/SpaceCenterSettings.cfg#L188). In addtion, some resources are simply more expensive per litre.

## Integration Info Window

The Integration Info Window is the primary overview for stats related to your craft. The BP and EC values (explained below) can be shown by opening the debug console (Alt-F12 by default).

<img width="277" height="430" alt="image" src="https://github.com/user-attachments/assets/6f1afdb3-216e-4ba4-af61-952806e82fe4" />

**Effective cost (EC)** is a unitless metric based solely on the parts/resources present on a rocket. It primarily is used to compare two rockets intended to perform similar tasks. A rocket with lower EC is cheaper and faster to integrate, all other variables being equal. The effective cost of a rocket is the sum of the effective costs of all its parts and resources, multiplied by any global cost modifiers (human-rated, nuclear).

> [!WARNING]
> Effective cost is **not** a fund value, because it ignores factors such as engineer efficiency and speed modifiers. It is only useful as a metric *because* it ignores these factors, so designs can be compared across different game-states. The actual cost you pay is better represented through the Net Salary and Launch Cost values. 

Effective cost translates into **Build Points (BP)** through a [quasi-linear formula](https://www.desmos.com/calculator/22cy1gbfrp). Build Points are the actual resources that engineers produce. 1 engineer produces 0.0025 BP/s = 216 BP/day while active, which is then multiplied by efficiency and other leader effects. 

> [!NOTE]
> The EC -> BP curve has a multiplier for cheap crafts (<4200 EC) that reduces their build cost.

The BP of the craft divided by the BP rate produced by the engineers of the LC gives the total **Integration Time** reported by the window. 

> [!NOTE]
> This integration time takes into account global leader effects on integration speed, but does *not* take into account conditional effects tied to resource amounts (e.g. Nambi Narayanan's +5% to integration speed on rockets with >10kL of LH2), effects that target specific part types (e.g. Douglas Aircraft Company's +300% integration speed to isogrid tanks), or LC efficiency gain. These three factors are the usual cause of any discrepancy between the reported integration time and the actual integration time.

**Rollout Time** is calculated based on the difference between EC and purchase cost, and takes longer the higher that difference is. Likewise, Launch Cost = Rollout Cost + Reconditioning Cost is calculated based on the same difference. 

**Rollout Cost** is based on a plethora of different factors, including LC mass, whether the LC and/or craft are human-rated or not, as well as the difference between EC and purchase cost (again). Reconditioning Cost is one-fifths of the Rollout Cost. It is frankly easiest to just use the given Launch Cost as a reference.

## Cost Breakdown Window

<img width="515" height="506" alt="image" src="https://github.com/user-attachments/assets/6843a397-ab4c-493c-b7e2-8461c670ef94" />

This window shows the part-by-part breakdown of the total effective cost of your current rocket, as well as the effective cost after conditional integration speed effects are applied. You probably want to check the cost for a tooled rocket, since the effective cost of an untooled rocket is significantly higher.

For each part, it shows the individual effective cost contributed by that part. That includes the cost of any resources present inside the part (though those are usually considered separately).

> [!IMPORTANT]
> The current implementation does not apply global tags to all parts in the part display list, only those that have the global tag. The Gemini L Cabin in the screenshot above is properly receiving the 1.25x global cost multiplier for a human-rated part, but the avionics and engines are not. This is mainly relevant for crewed vehicles, as well as those using nuclear engines.