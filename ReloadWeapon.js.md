## Purpose

Allows players to reload their weapons, not by the name of the ammo attribute but by the name of the weapon that created the ammo attribute.

## Usage

**!Reload \<weapon phrase\>** (Players and GM)

Uses the weapon phrase to search your attributes for one beginning with "Ammo - " while the rest of the attribute's name must match the weapon phrase. See [MatchingObjs.js](https://github.com/kyleady/Roll20-Rogue-Trader-API/wiki/MatchingObjs.js).

If no Ammo attribute is found, the user will be informed that a clip for that weapon doesn't exist yet.

If too many clips match (such as trying to reload your bolter when you have an Astartes Heavy Bolter and an Astartes Godwyn Bolter), you will be asked to pick one.

Otherwise the Ammo attribute will use [AttributeHandler.js](https://github.com/kyleady/Roll20-Rogue-Trader-API/wiki/AttributeHandler.js) to set it to its max value. It will not look up what the Weapon thinks its max value should be, so you can make custom clip sizes and this API Command will not care.

**!Reload all** (Players and GM)

Will delete every Clip Attribute and Local Clip Attribute (see [LocalAttributes.js](https://github.com/kyleady/Roll20-Rogue-Trader-API/wiki/LocalAttributes.js)) the selected token has.

## Requirements

* [CentralInput.js](https://github.com/kyleady/Roll20-Rogue-Trader-API/wiki/CentralInput.js)
* [EachCharacter.js](https://github.com/kyleady/Roll20-Rogue-Trader-API/wiki/EachCharacter.js)
* [LocalAttributes.js](https://github.com/kyleady/Roll20-Rogue-Trader-API/wiki/LocalAttributes.js)
* [MatchingObjs.js](https://github.com/kyleady/Roll20-Rogue-Trader-API/wiki/MatchingObjs.js)
* [Whisper.js](https://github.com/kyleady/Roll20-Rogue-Trader-API/wiki/Whisper.js)
