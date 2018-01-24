## Purpose

Shorthand for [AddCounter.js](https://github.com/kyleady/Roll20-Rogue-Trader-API/wiki/AddCounter.js), for using Power Armour Pain Suppressants. It not only tracks how long the effect is being ignored, it also tracks how many Pain Suppressants that token has used.

## Usage

#### !Pain Suppress \<input text\> (Players and GM)

Uses [AttributeValue.js](https://github.com/kyleady/Roll20-Rogue-Trader-API/wiki/AttributeValue.js) to find "Ammo - Pain Suppressants" to determine the number of remaining Pain Suppressants the selected token has. Note that this clip will work with [ReloadWeapon.js](https://github.com/kyleady/Roll20-Rogue-Trader-API/wiki/ReloadWeapon.js).

If no Pain Suppressants remain, it will warn the user and stop here.

It will otherwise reduce the number of Pain Suppressants by 1, and report the remaining Pain Suppressants to the user.

It will then use [AddCounter.js](https://github.com/kyleady/Roll20-Rogue-Trader-API/wiki/AddCounter.js) to add a counter to the turn tracker. The counter will note the Graphic Name and the input text, suggested to be the Critical Result that is being delayed. It will also roll a D10 to determine how long the Pain Suppressant lasts.


## Requirements
* [AddCounter.js](https://github.com/kyleady/Roll20-Rogue-Trader-API/wiki/AddCounter.js)
* [AttributeValue.js](https://github.com/kyleady/Roll20-Rogue-Trader-API/wiki/AttributeValue.js)
* [CentralInput.js](https://github.com/kyleady/Roll20-Rogue-Trader-API/wiki/CentralInput.js)
* [Whisper.js](https://github.com/kyleady/Roll20-Rogue-Trader-API/wiki/Whisper.js)

