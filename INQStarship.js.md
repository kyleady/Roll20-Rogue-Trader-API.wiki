## Purpose

The INQ Starship Prototype was made to organize all of the details of a starship into an accessible object, such as weapons, speed, maneuverability, void shields, etc

## Usage

#### new INQStarship()

The INQStarship Prototype is currently unable to parse Roll20 character objects.


#### INQStarship.prototype.bonus(characteristic)

Returns the total Characteristic bonus for the specified stat in the form of an integer.

Bonus = Floor(Characteristic/10) + Unnatural Characteristic

#### INQStarship.prototype.toCharacterObj(isPlayer)

Uses the details of the INQStarship to make a new Roll20 character.

If isPlayer is true, the notes will be written in the bio. If false, they will be written in the gmnotes. By default isPlayer is false.

## Requirements

* [Whisper.js](https://github.com/kyleady/Roll20-Rogue-Trader-API/wiki/Whisper.js)
* [INQ Prototypes](https://github.com/kyleady/Roll20-Rogue-Trader-API/wiki/INQ-Prototypes)

