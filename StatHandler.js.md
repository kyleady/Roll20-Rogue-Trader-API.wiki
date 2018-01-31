## Purpose

Uses [AttributeHandler.js](https://github.com/kyleady/Roll20-Rogue-Trader-API/wiki/AttributeHandler.js) for the specific Roll20 Attributes used by [INQCharacter](https://github.com/kyleady/Roll20-Rogue-Trader-API/wiki/INQCharacter)s, [INQVehicle](https://github.com/kyleady/Roll20-Rogue-Trader-API/wiki/INQVehicle)s, and [INQStarship](https://github.com/kyleady/Roll20-Rogue-Trader-API/wiki/INQStarship)s. This file also contains two functions: one for allowing alternate names of stats and the other is for determining which stats correspond to which token bars.

## Usage

**![max] \<characteristic\> \<operator\> [\<modifier sign\> \<modifier absolute value\>]** (Players and GM)

This is an alternate API Command for [StatHandler.js](https://github.com/kyleady/Roll20-Rogue-Trader-API/wiki/StatHandler.js) that does not require you to include the word attr in your API Command to signify that this is an attribute you are working with. However, it is limited to the following attributes:

* WS
* BS
* S
* T
* Ag
* It, In, It, or Int
* Wp
* Per, Pe, or Pr
* Fe or Fel
* Fate
* Insanity
* Corruption or Cor
* Renown
* Psy Rating
* Wounds
* Fatigue
* Structural Integrity
* Tactical Speed
* Aerial Speed
* Crew
* Population
* Moral
* Void Shields
* Turret
* Manoeuvrability 
* Detection
* Hull
* Armour_H
* Armour_RA
* Armour_LA
* Armour_B
* Armour_RL
* Armour_LL
* Armour_F
* Armour_S
* Armour_R
* Armour_P
* Armour_A
* Profit Factor 

Note that Profit Factor is a Party Stat, meaning that the only Profit Factor in the campaign will be edited no matter who is selected.

#### getProperStatName(statName)

*statName* is a string. This function determines which stat the user intended to specify, outputting it with perfect capitalization and spelling.

#### defaultToTokenBars(statName)

*statName* is a string. Returns the name of the token bar that represents *statName*. If no bar represents *statName*, `undefined` will be returned.

The following stats are recognized as token bars: 
* `'Fatigue'`, `'Population'`, and `'Tactical Speed'` => `'bar1'`
* `'Fate'`, `'Morale'`, and `'Aerial Speed'` => `'bar2'`
* `'Wounds'`, `'Hull'`, and `'Structural Integrity'` => `'bar3'`