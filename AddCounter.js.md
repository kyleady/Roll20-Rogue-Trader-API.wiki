## Purpose

Allows the GM to insert a counter to the turn tracker that decreases by 1 every turn. This allows the GM to keep track of temporary effects such as Stuns and temporary Combat Bonuses.

## Usage

<strong>!Add Counter \<text\> \<turns\></strong> (GM only)

Adds a turn to the turn tracker with the given text as the name of the turn with a counter (initiative value) equal to the given turns. The turn will be placed at the head of the initiative order. Whenever the counter returns to the top of the initiative order, its counter will reduce by 1.

## Requirements

* CarefulParse.js
* [CentralInput.js](https://github.com/kyleady/Roll20-Rogue-Trader-API/wiki/CentralInput.js)