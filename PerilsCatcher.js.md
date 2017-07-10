## Purpose

Watches Wp, WS, and BS rolls for unfortunate events. Records variables at the same time.

## Usage

When Wp, WS, or BS is rolled against through [StatRoll.js](https://github.com/kyleady/Roll20-Rogue-Trader-API/wiki/StatRoll.js), this script will do the following:
* Uses saveHitLocation() from [ApplyArmour.js](https://github.com/kyleady/Roll20-Rogue-Trader-API/wiki/ApplyArmour.js) on the roll.
* Store the number of successes as a negative number to be converted into hits with [ManualHitsConversion.js](https://github.com/kyleady/Roll20-Rogue-Trader-API/wiki/ManualHitsConversion.js).
* Store the number of successes as 0 if the roll failed.
* Announce to everyone if a Wp check had a 9 in the ones place of the roll.
* Announce to everyone if a BS check might have Jammed or Overheated.

## Requirements

Reacts to rolls made by [StatRoll.js](https://github.com/kyleady/Roll20-Rogue-Trader-API/wiki/StatRoll.js).