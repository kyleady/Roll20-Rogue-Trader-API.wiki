## Purpose

Allows the players to quickly roll against their stats, adding in modifiers, and adding bonus successes from Unnatural Characteristics (Using the rules to Unnatural Characteristics from [Black Crusade](https://www.fantasyflightgames.com/en/products/black-crusade/)) activated with one API command in the Chat Window, showing the results in terms of successes rolled and potential unnatural successes.

## Usage

**![gm]WS[ (+|-)\<modifier>]**  
**![gm]BS[ (+|-)\<modifier>]**  
**![gm]S[ (+|-)\<modifier>]**  
**![gm]T[ (+|-)\<modifier>]**  
**![gm]Ag[ (+|-)\<modifier>]**  
**![gm]Wp[ (+|-)\<modifier>]**  
**![gm]Pr[ (+|-)\<modifier>]**  
**![gm]It[ (+|-)\<modifier>]**  
**![gm]Fe[ (+|-)\<modifier>]**  
   Rolls a D100 against the named stat for each selected character, determining the number of successes. If a selected character's Ag was 34, **!Ag** would roll (34 + 0 - D100)/10. It would be more accurate to do Math.floor((34 + 0 - D100)/10), but I have always enjoyed seeing how close they came to another success. The output is in the form of a [Roll Template](https://wiki.roll20.net/Roll_Templates).

## Requirements

## Future Work