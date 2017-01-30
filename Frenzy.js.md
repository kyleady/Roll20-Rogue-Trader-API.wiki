## Purpose

Frenzy.js allows players to mark the selected tokens with a red dot for frenzy while adding in all of their stat changes for frenzy with just one API Command. This script also provides an API Command for undoing frenzy.

## Usage

**!Frenzy** (Players and GM)

Every selected token (see [eachCharacter()](https://github.com/kyleady/Roll20-Rogue-Trader-API/wiki/EachCharacter.js)) will be given the red dot status marker if they do not already have a red dot. Only those newly marked with a red dot will have their stats modified for frenzy. The System will announce who is now frenzied.
* WS +10
* BS - 20
* S + 10
* T + 10
* Wp +10
* It - 20

**!Unfrenzy** (Players and GM)

Every selected token (see [eachCharacter()](https://github.com/kyleady/Roll20-Rogue-Trader-API/wiki/EachCharacter.js)) will have the red dot status marker removed if they had a red dot. Only those who had the red dot removed will have their stats modified by the negative of frenzy. I cannot know what other temporary modifications have been done to your stats, so I do not reset your stats to maximum. The system will announce who is no longer frenzied.

* WS -10
* BS + 20
* S - 10
* T - 10
* Wp -10
* It + 20

## Requirements

* [EachCharacter.js](https://github.com/kyleady/Roll20-Rogue-Trader-API/wiki/EachCharacter.js)
* [StatHandler.js](https://github.com/kyleady/Roll20-Rogue-Trader-API/wiki/StatHandler.js)
* [Whisper.js](https://github.com/kyleady/Roll20-Rogue-Trader-API/wiki/Whisper.js)