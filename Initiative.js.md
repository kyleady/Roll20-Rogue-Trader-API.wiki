## Purpose

These API Commands allow the GM to setup initiative order before combat and edit it during. They also allow players to view their initiative formula ahead of time.

## Usage
**!Initiative \<inquiry operator\> [\<modifier\>]** (Players and GM)

* inquiry operator is limited to the following
  * ? - whispers the Initiative formula for the selected character such as 4 + D10 to the user.
  * ?+ - whispers the Initiave formula for the selected character plus the modifier given.
  * ?- - whispers the Initiative formula for the selected character minus the modifier given.
  * ?* - whispers the Initiative formula for the selected character with the bonus (and not the die roll) multiplied by the modifier.
  * ?/ - whispers the Initiative formula for the selected character with the bonus (and not the die roll) divided by the modifier.
* modifier is an integer used to modify the Initiative formula whispered to the user.

**!Initiative [\<operator\> \<modifier\>]** (GM only)

* operator accepts the following
  * \+ - rolls initiative and adds in the modifier.
  * \- - rolls initiative and subtracts out the modifier.
  * \* - rolls initiative with bonus to the roll multiplied by the modifier.
  * / - rolls initiative with bonus to the roll divided by the modifier.
  * = - sets the initiative roll equal to the modifier.
  * += - adds the modifier to the previous initiative roll.
  * -= - subtracts the modifier from the previous initiative roll.
  * *= - multiplies the previous initiative roll by the modifier.
  * /= - divides the previous initiative roll
  * If no operator is included, initiative is rolled without modification.
* modifier is an integer used to modify any Initiative rolls or edits.


Rolls D10+Ag Bonus for each selected character and D10+Detection Bonus for each selected starship. The function then plugs each roll into the turn tracker in descending numerical order. The following Talents will be taken into account when rolling Initiative:
  * Paranoia 
  * Lightning Reflexes

The initiative roll for each player controlled token will be publicly announced. Otherwise the initiative roll will be whispered to the gm. This keeps the Ag Bonus of the NPC private, as the actual roll is shown.

If a token already had their initiative listed on the turn tracker, the new roll will replace the old roll.

If you attempt to edit an Initiative roll that is not there yet, a new one will be made with the given modifiers.

If you attempt to set an Initiative roll equal to a number with **!Init = \<modifier\>** when it has not been rolled yet, it will skip the new roll and just set the roll equal to the modifier.

If new Initiative rolls were added to an existing turn order or Initiative rolls were edited, they will be moved to maintain the descending order. If the Initiative is already out of descending order, the new rolls will be placed at the end of the turn order.

Keep in mind that selecting a large group of tokens and re-rolling their initiative will replace their rolls one at a time. This means that if the turn order had already started moving, such as [5, 3, 20,14, 10], replacing the turns one at a time will preserve the turn order as best it can. For example, if the re-rolls were done in this order, 5->8, 14->7, 20->15, 10->12, 3->6 then the resulting turn order would be [12, 8, 7, 6, 15]. If you use **!Init Reset** before re-rolling everyone's initiative, or if the turn order is already starting with the highest number, you will not run into this issue.

**!Initiative Reset**

**!Initiative Clear** (GM only)

Clears out every turn from the turn tracker.

## Requirements

* [AttributeValue.js](https://github.com/kyleady/Roll20-Rogue-Trader-API/wiki/AttributeValue.js)
* [CentralInput.js](https://github.com/kyleady/Roll20-Rogue-Trader-API/wiki/CentralInput.js)
* [EachCharacter.js](https://github.com/kyleady/Roll20-Rogue-Trader-API/wiki/EachCharacter.js)
* [INQ Prototypes](https://github.com/kyleady/Roll20-Rogue-Trader-API/wiki/INQ-Prototypes)
* [NumberModifier.js](https://github.com/kyleady/Roll20-Rogue-Trader-API/wiki/NumberModifier.js)
* [Whisper.js](https://github.com/kyleady/Roll20-Rogue-Trader-API/wiki/Whisper.js)
