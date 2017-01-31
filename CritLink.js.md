## Purpose

This was created before [Find.js](https://github.com/kyleady/Roll20-Rogue-Trader-API/wiki/Find.js) and fulfills a similar function, providing a link to the critical effects table you request. However, this API Command will look at the Damage Variables from [Damage](https://github.com/kyleady/Roll20-Rogue-Trader-API/wiki/Damage) to determine the Critical Effects Table if no inputs are given.

## Usage

!Crit ? [\<type\>] [\<location\>]

* type specifies the damage type or the target type. If not included, it will use the DamType in the Damage Variables. The following types are accepted:
  * E or Energy
  * I or Impact
  * R Or Rending
  * X or Explosive
  * S or Starship
  * V or Vehicle
* location specifies the hit location. If not included, it will use the OnesLocation and TensLocation in the Damage Variables to determine the Hit Location. Starship and Vehicle Critical Effects tables do care about hit location. The following locations are accepted:
  * H or Head
  * RA or Right Arm
  * LA or Left Arm
  * B or Body
  * RL or Right Leg
  * LL or Left Leg

A link to the handout with the name \<damage type\> Critical Hit [- \<hit location\>].

* damage type is one of the following:
  * Vehicle
  * Starship
  * Impact
  * Rending
  * Energy
  * Explosive
* hit location is one of the following
  * Head
  * Arm
  * Body
  * Leg


## Requirements

* [CentralInput.js](https://github.com/kyleady/Roll20-Rogue-Trader-API/wiki/CentralInput.js)
* [GetLink.js](https://github.com/kyleady/Roll20-Rogue-Trader-API/wiki/GetLink.js)
* [Whisper.js](https://github.com/kyleady/Roll20-Rogue-Trader-API/wiki/Whisper.js)