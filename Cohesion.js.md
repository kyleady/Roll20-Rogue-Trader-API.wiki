## Purpose
Cohesion.js allows players to manage, check, and roll against the Cohesion of the Squad without opening any particular handout. These functions allow the players to quickly spend and restore Cohesion points as they activate Squad Mode Abilities, take Cohesion Damage, recover lost Cohesion, and roll to enter Squad Mode. Further, they can quietly check on the current Cohesion of the Squad.

## Usage
**!Cohesion** (Players and GM)

   The system publicly rolls a D10 against the Squad's current Cohesion. Though Roll20 uses D10 < Cohesion, it functions as D10 <= Cohesion.

**![max] Cohesion += \<operator\> [\<modifier sign\> \<modifier absolute value\>]** (Players and GM)  

Utilizes the [statHandler()](https://github.com/kyleady/Roll20-Rogue-Trader-API/wiki/StatHandler.js) function with options["partyStat"] enabled. This allows the players to view and modify the one Cohesion attribute in the Campaign despite what they are selecting at the time.


## Requirements
* Must have a Cohesion Attribute somewhere in the Campaign.
* [CentralInput.js](https://github.com/kyleady/Roll20-Rogue-Trader-API/wiki/CentralInput.js)
* [StatHandler.js](https://github.com/kyleady/Roll20-Rogue-Trader-API/wiki/StatHandler.js)
* [Whisper.js](https://github.com/kyleady/Roll20-Rogue-Trader-API/wiki/Whisper.js)