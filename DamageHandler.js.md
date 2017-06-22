## Purpose

Allows the GM to manipulate the Damage Variables after an attack was made. Edits are typically made to the current values. This allows the GM to adjust the damage for [Cover](https://github.com/kyleady/Roll20-Rogue-Trader-API/wiki/Cover.js) then reset the damage to its original value. The GM can also add in bonus damage, hits, etc for unusual circumstances or special rules.

## Usage

**![max] \<damage variable\> \<operator\> [\<modifier sign\> \<modifier absolute value\>]** (GM only)

See the [statHandler()](https://github.com/kyleady/Roll20-Rogue-Trader-API/wiki/StatHandler.js) function for more details.

See [Damage](https://github.com/kyleady/Roll20-Rogue-Trader-API/wiki/Damage) for a list of the Damage Variables.

**!attack = max** (GM only)

Resets every Damage Variable to their max value.

**![max] attack ?** (GM only)

Whispers the max or current damage variables to the GM.

**!target = \<hit location\>** (GM only)

The following locations are valid
* Head
* Right Arm
* Left Arm
* Body
* Right Leg
* Left Leg
* Front
* Side
* Rear
* Starboard
* Port
* Aft
* Motive Systems
* Hull
* Weapon
* Turret

## Requirements

The Damage Variables must exist somewhere in the campaign. See [Damage](https://github.com/kyleady/Roll20-Rogue-Trader-API/wiki/Damage).

* [StatHandler.js](https://github.com/kyleady/Roll20-Rogue-Trader-API/wiki/StatHandler.js)