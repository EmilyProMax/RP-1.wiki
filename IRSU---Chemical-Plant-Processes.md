# Kerbalism ISRU and Chemical Plant Processes

This reference covers the **Chemical Plant** and full-size **ISRU** configurations in this RP-1 / Realism Overhaul installation. Resource rates are in KSP resource units per second (usually L/s). Converter rates are per process-capacity unit; multiply by the controller's capacity for the configured total rate.

The part unlocks are separate from the process requirements: the Chemical Plant part requires `spaceExploration`, and the ISRU part requires `lifeSupportNF`.

## Chemical Plant

| Process or setup | Required tech | Inputs (units/s) | Outputs (units/s) |
|---|---|---|---|
| Water Electrolysis | Long-Term Life Support and ISRU (`longTermLifeSupport`) | ElectricCharge: 0.178486<br>Water: 0.000011248 | Hydrogen: 0.014<br>Oxygen: 0.007 |
| Sabatier Process | Advanced Life Support and ISRU (`advancedLifeSupport`) | ElectricCharge: 0.8<br>CarbonDioxide: 0.0172683775<br>Hydrogen: 0.064721246 | Water: 0.0000259988<br>LqdMethane: 0.0000271941 |
| MOXIE | Advanced Life Support and ISRU (`advancedLifeSupport`) | ElectricCharge: 0.24<br>CarbonDioxide: 0.01409853921 | Oxygen: 0.007092198582 |
| Plasma Methane Pyrolosis | Advanced Life Support and ISRU (`advancedLifeSupport`) | ElectricCharge: 0.7<br>LqdMethane: 0.0000271941 | Hydrogen: 0.00447458318 |
| Molten Regolith Pyrolosis | Long-Term Life Support and ISRU (`longTermLifeSupport`) | ElectricCharge: 1.444247885<br>Regolith: 0.0000027667584 | Oxygen: 0.007 |
| Waste Incinerator | Efficient Life Support and ISRU (`efficientLifeSupport`) | Waste: 0.0001082667<br>Oxygen: 0.1589194249 | CarbonDioxide: 0.1497439605<br>Water: 0.0000131259<br>ElectricCharge: 0.005 |
| CO2 Filter (capture setup) | Long-Term Life Support and ISRU (`longTermLifeSupport`) | Atmospheric CarbonDioxide: up to 0.043<br>ElectricCharge: 1.5 | CarbonDioxide: up to 0.043 |

## ISRU

| Process or setup | Required tech | Inputs (units/s) | Outputs (units/s) |
|---|---|---|---|
| SE-RWGS | Near Future Life Support and ISRU (`lifeSupportNF`) | ElectricCharge: 38.0630714<br>CarbonDioxide: 0.8433582486<br>Hydrogen: 1.044616251 | LqdMethane: 0.0008827766639<br>LqdOxygen: 0.001185518392 |
| Molten Regolith Pyrolosis | Near Future Life Support and ISRU (`lifeSupportNF`) | ElectricCharge: 1.444247885<br>Regolith: 0.0000027667584 | Oxygen: 0.007 |
| HTP Synthesis | Advanced Life Support and ISRU (`advancedLifeSupport`) | ElectricCharge: 0.1<br>Hydrogen: 0.1162138813<br>Oxygen: 0.084 | Water: 0.0000106018366<br>HTP: 0.00009541652939 |
| Haber-Bosch Process | Efficient Life Support and ISRU (`efficientLifeSupport`) | ElectricCharge: 0.3685524471<br>Hydrogen: 0.2706260197<br>Nitrogen: 0.08992230669 | Ammonia: 0.1778176725 |
| Ostwald Process | Efficient Life Support and ISRU (`efficientLifeSupport`) | ElectricCharge: 0.1<br>Oxygen: 0.084<br>Ammonia: 0.04683803641 | Water: 0.00005716845<br>NTO: 0.00006710384483 |
| Hydrazine Production | Efficient Life Support and ISRU (`efficientLifeSupport`) | ElectricCharge: 0.01679760881<br>Ammonia: 0.1778176725<br>HTP: 0.00009541652939 | Water: 0.0001446909606<br>Hydrazine: 0.0001281595396 |
| CO2 Sorption Pump (capture setup) | Near Future Life Support and ISRU (`lifeSupportNF`) | Atmospheric CarbonDioxide: up to 4.2<br>ElectricCharge: 1.8 | CarbonDioxide: up to 4.2 |
| Water Electrolysis | Near Future Life Support and ISRU (`lifeSupportNF`) | ElectricCharge: 0.178486<br>Water: 0.000011248 | Hydrogen: 0.014<br>Oxygen: 0.007 |
| Sabatier Process | Advanced Life Support and ISRU (`advancedLifeSupport`) | ElectricCharge: 0.8<br>CarbonDioxide: 0.0172683775<br>Hydrogen: 0.064721246 | Water: 0.0000259988<br>LqdMethane: 0.0000271941 |

## Notes

- Atmospheric CO2 filter/pump setups harvest CarbonDioxide from the local atmosphere rather than consuming stored CarbonDioxide. Their listed capture rates are configured base rates and may be limited by atmospheric conditions; ElectricCharge is consumed at the listed rate.
- The rates above are the recipe rates from the installed RO profile, not a promise of the exact vessel throughput. ProcessController capacity scales converter rates, and the active setup and available resources determine actual operation.
- MOXIE discards carbon monoxide. Methane pyrolosis has its Ethylene output disabled. Molten regolith pyrolosis discards the remaining metal.
- Resource names match the installed Kerbalism RO profile. `ElectricCharge` is included as an input or output where the recipe consumes or generates power.
- Process tech requirements are shown separately from the parts' own unlock requirements.

## Sources

- Process setups and part requirements: GameData/KerbalismConfig/System/ISRU.cfg
- Resource recipes: GameData/KerbalismConfig/Profiles/ROKerbalism.cfg
- RP-1 tech node names: GameData/RP-1/Tree/RP0TechTree.cfg