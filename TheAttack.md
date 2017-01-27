## Purpose

This API Command wraps up all the details of rolling to hit, rolling damage, and keeping track of weapon ammunition while taking into account the benefits of the weapon being used and the character using the weapon.

## Usage

**!use weapon \<weapon name\>\<options hash\>** (Players and GM)

* weapon name is used to find the weapon the selected characters are using. See [MatchingObjs.js](https://github.com/kyleady/Roll20-Rogue-Trader-API/wiki/MatchingObjs.js).
* options hash can specify the following
  * Ammo - used to find the Special Ammunition the selected characters are using. See [MatchingObjs.js](https://github.com/kyleady/Roll20-Rogue-Trader-API/wiki/MatchingObjs.js). By default no special ammunition is used.  
  * custom - do not search for custom weapons. By default this is false.
  * customAmmo - do not search for custom special ammunition. By default this is false.
  * EffectivePR - the effective Psy Rating of the Character. By default this is the character's Psy Rating.
  * freeShot - should the ammo cost be 0? By default this is false.
  * Modifier - the numerical bonus to the roll to hit. By default this is false.
  * RoF - the action that the character is using to fire the weapon. By default this is Single. The following are recognized.
    * Single
    * Semi Auto
    * Full Auto
    * Called Shot
    * All Out Attack 
  * whisper - should this attack be privately whispered to the GM? By default NPC attacks are whispered to the GM and player attacks are made publicly.
  * Any details of the weapon can be overwritten. Arrays such as Special will by added to instead of overwritten. See [INQWeapon.js](https://github.com/kyleady/Roll20-Rogue-Trader-API/wiki/INQWeapon.js)

## Requirements

