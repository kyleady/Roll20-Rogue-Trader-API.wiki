## Purpose

When writing a custom character, with custom weapons, this API Command will convert the weapon into an Roll20 Ability for use with [TheAttack](https://github.com/kyleady/Roll20-Rogue-Trader-API/wiki/TheAttack).

## Usage

#### !Import Weapon \<weapon name\> (\<weapon details\>)

Uses [INQWeaponNoteParser.js](https://github.com/kyleady/Roll20-Rogue-Trader-API/wiki/INQWeaponNoteParser.js) to make an [INQWeapon](https://github.com/kyleady/Roll20-Rogue-Trader-API/wiki/INQWeapon.js) out of your input. It then uses INQWeapon.prototype.toAbility() to give every selected character an ability to use that weapon.

Adjusts the weapon damage based on the following details:
* Strength Bonus of the Character
* Fist
* Mighty Shot
* Crushing Blow

If no character is selected, the API Command will warn the user and abort.

## Requirements

* [INQPrototypes](https://github.com/kyleady/Roll20-Rogue-Trader-API/wiki/INQPrototypes)
* [EachCharacter.js](https://github.com/kyleady/Roll20-Rogue-Trader-API/wiki/EachCharacter.js)
* [CentralInput.js](https://github.com/kyleady/Roll20-Rogue-Trader-API/wiki/CentralInput.js)