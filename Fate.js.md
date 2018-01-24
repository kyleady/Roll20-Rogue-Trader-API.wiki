## Purpose
Fate.js allows players to spend a Fate Point from the chat window. Often times players have just failed a roll or will want to add a success to a passed test. These simple functions allow them to spend a single Fate Point and immediately get a report of how many Fate Points remain. However, it is too difficult to predict every possible use of the Fate Point, so no action is taken by this API Command after the Fate Point is spent.

## Usage
**!Fate** (Players and GM)

   Makes every selected token (see [EachCharacter.js](https://github.com/kyleady/Roll20-Rogue-Trader-API/wiki/EachCharacter.js)) attempt to spend a Fate Point. Each one will either whisper to the user that they have already spent all their Fate Points or if they have remaining Fate Points they will announce that they are spending a Fate Point.

If they successfully spent a Fate Point, a whisper will be sent to the user detailing how many Fate Points remain.

## Requirements

* Announce.js
* [AttributeValue.js](https://github.com/kyleady/Roll20-Rogue-Trader-API/wiki/AttributeValue.js)
* CentralInput.js
* [EachCharacter.js](https://github.com/kyleady/Roll20-Rogue-Trader-API/wiki/EachCharacter.js)
* [Whisper.js](https://github.com/kyleady/Roll20-Rogue-Trader-API/wiki/Whisper.js)