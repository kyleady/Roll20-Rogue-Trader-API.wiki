## Purpose

This was originally intended to be a counterpart to [AddWeapon.js](https://github.com/kyleady/Roll20-Rogue-Trader-API/wiki/AddWeapon.js), removing all of the weapons given at the end of the mission. Unfortunately I cannot predict how players will edit their Token Actions, one example may be renaming a Standard Issue Bolt Pistol and a Requisitioned Bolt Pistol from Bolt Pistol and Bolt Pistol 2 to Right Bolt Pistol and Left Bolt Pistol. I have elected to manually remove the Token Actions instead.

## Usage

**!End Mission** (GM only)

For each selected character, deletes everything within Weapons(Requisitioned), deletes every Ammo Attribute, and sets the current value of every attribute the character has to its max value. It does not delete any of the Token Actions the character has.

## Requirements

* [CentralInput.js](https://github.com/kyleady/Roll20-Rogue-Trader-API/wiki/CentralInput.js)
* [EachCharacter.js](https://github.com/kyleady/Roll20-Rogue-Trader-API/wiki/EachCharacter.js)
* [Whisper.js](https://github.com/kyleady/Roll20-Rogue-Trader-API/wiki/Whisper.js)