## Purpose

The INQCharaterParser was made primarily to parse the bio/gmnotes of a Roll20 character. However, it also gathers other details of the character such as all the Attributes, controlledby, and the [INQObject.js](https://github.com/kyleady/Roll20-Rogue-Trader-API/wiki/INQObject.js) details.
## Usage

It is suggested that you do not use this prototype directly. Instead, let new INQCharacter() make use of it.

Once the the bio/gmnotes are parsedby the [INQParser.js](https://github.com/kyleady/Roll20-Rogue-Trader-API/wiki/INQParser.js), the content will be organized as follows
* Lists with weapon, skill, talent, trait, gear, or psychic power in their name will be saved. If multiple lists with similar names are found, they will be added to one another. All other lists will be ignored.
* Tables that have move in their name or are unnamed will be saved as Movement. All other tables will be ignored.
* Rules will be stored in the Special Rules of the INQCharacter.
* Misc content will be ignored.

## Requirements

* [INQ Prototypes](https://github.com/kyleady/Roll20-Rogue-Trader-API/wiki/INQ-Prototypes.js)