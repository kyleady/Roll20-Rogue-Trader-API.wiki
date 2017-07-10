## Purpose

While a vehicle character sheet does not need a pilot, it can be useful for when the GM wants to fire a weapon. Having all those stats in one place can definitely speed things up.

## Usage

**!Add Pilot \<pilot keywords\>** (GM only)

Uses the keywords to search the Roll20 character sheets for a matching pilot. If no matches are found, the GM will be warned. If too many matches are found, the System will ask the user to specify.

The pilot will be added to each token with a character sheet that is selected.

Adds a copy of every Attribute the pilot has onto the vehicle, resetting any value to its max value.

**The following will be disabled until fetching and editing Character Bio's becomes more reliable**: Adds a line break to the end of the vehicle's gmnotes. After which, the bio and the gmnotes of the pilot are copy-pasted onto the end of the gmnotes of the vehicle.

## Requirements

* [CentralInput.js](https://github.com/kyleady/Roll20-Rogue-Trader-API/wiki/CentralInput.js)
* [EachCharacter.js](https://github.com/kyleady/Roll20-Rogue-Trader-API/wiki/EachCharacter.js)
* [Whisper.js](https://github.com/kyleady/Roll20-Rogue-Trader-API/wiki/Whisper.js)