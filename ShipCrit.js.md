## Purpose

A way to not only mark the lasting Critical Effects on Starships but also their cumulative effects. Roll20 does allow you to manually mark status effects, but you must use the API to mark a number with each one.

## Usage

**!Crit \<operator\> \<crit\> [\<quantity\>]** (GM only)

* operator is either += or -=, which either adds status markers or removes them respectively.
* crit is the specific critical effect you want to add or remove. The following are recognized.
  * 1 or Depressurized - uses "status_edge-crack"
  * 2 or Damaged - uses "status_spanner"
  * 3 or Sensors - uses "status_bleeding-eye"
  * 4 or Thrusters - uses "status_cobweb"
  * 5 or Fire - uses "status_half-haze"
  * 6 or Engines - uses "status_snail"
  * 7 or Unpowered - uses "status_lightning-helix"
* quantity allows you to specify how many times to apply this critical effect. If quantity is negative, you will remove instead of add and add instead of remove. If no quantity is specified, it will default to +1.

If there is more than one of a ship crit, a red number will appear on the icon to inform everyone how many times the crit has been applied.

If you try to remove more of one status markers than are there, it will remove all of that status marker. For example, if a ship has three fires and you use **!Crit -= Fire 10** then all the fires will be removed. You cannot have a negative number of status effects. 

Once the crit has been applied, the GM will be informed of the Critical Effect added, just to be sure you got the one you were looking for, along with the total quantity of that critical effect.

## Requirements

* [CentralInput.js](https://github.com/kyleady/Roll20-Rogue-Trader-API/wiki/CentralInput.js)
* [EachCharacter.js](https://github.com/kyleady/Roll20-Rogue-Trader-API/wiki/EachCharacter.js)
* [Whisper.js](https://github.com/kyleady/Roll20-Rogue-Trader-API/wiki/Whisper.js)