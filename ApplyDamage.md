## Purpose

The process of applying all of the details of an attack to a character is a straightforward formula, but it involves being aware of many details. This API Command allows the GM to apply the damage of the most recent attack to every selected character.

## Usage

**!Dam[age]** (GM only)

This API seeks to modify the Wounds, Structural Integrity, or Hull of each selected Character, Vehicle, and Starship. If the damage brings that value below zero, a link to the Critical Effect table will be delivered along with a suggested Critical Effect.

**Warning**: The suggested Critical Effect is based off of my own system where the Critical Effect from Critical Damage is divided by the Wounds Bonus. This makes it so tougher creatures and vehicles do not suddenly die when they reach Critical Health. This does not affect Starships.

 It currently accounts for the following:

* Character Toughness
* Character Unnatural Toughness
* Felling
* Armour based on the Hit Location, see [DamageHandler.js](https://github.com/kyleady/Roll20-Rogue-Trader-API/wiki/DamageHandler.js)
* Penetration
* Magnitude Damage for Hordes
* Character Unnatural Wounds
* Vehicle Unnatural Structural Integrity

Instead of modifying the linked Character Sheet's Wounds, the Vehicle's Structural Integrity, or the Starship's Hull, the API Command edits the token's bar3 (the red bar). If it is linked to the previously mentioned Attribute, the Attribute will be modified when bar3 is modified. If the creature is just one of many, an unlinked bar3 will allow each creature to keep track of their Wounds separately.

After the attack has modified the target's health, the GM will be informed of the exact health lost. The System will also publicly announce the % of the target's max health that was lost (rounded to the nearest percent).

This API Command makes use of the [eachCharacter()](https://github.com/kyleady/Roll20-Rogue-Trader-API/wiki/EachCharacter.js) function.

This API Command makes use of the [attrValue()](https://github.com/kyleady/Roll20-Rogue-Trader-API/wiki/AttributeValue.js) function.

## Requirements
* [ApplyDamage](https://github.com/kyleady/Roll20-Rogue-Trader-API/wiki/ApplyDamage)
* [AttributeValue](https://github.com/kyleady/Roll20-Rogue-Trader-API/wiki/AttributeValue.js)
* [EachCharacter.js](https://github.com/kyleady/Roll20-Rogue-Trader-API/wiki/EachCharacter.js)
* [Whisper.js](https://github.com/kyleady/Roll20-Rogue-Trader-API/wiki/Whisper.js)

