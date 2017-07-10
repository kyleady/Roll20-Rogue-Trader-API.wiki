## Purpose

A single function that can read and write character attributes. It can specify the character by character id, graphic id, or even not specify the character at all. If the graphic is a generic character and not a unique NPC, attrValue() will attempt to read and write from the token itself first. This allows different enemies to keep track of their own attributes such as ammo, temporary strength increases, and higher intelligence despite the fact that they all use the same character sheet.

## Usage

**attrValue(name, options)**  
* name is the exact name of the attribute you are attempting to access. The GM will be warned if that attribute does not exist.
* options allow for the following
  * alert - whether or not the GM should be warned if something goes wrong. By default this is true.
  * max - whether or not we are working with the max value instead of the current value. By default this is false.
  * graphicid - the id of the token which represents the character that holds the attribute you are trying to access.
  * characterid - the id of the character that holds the attribute you are trying to access.
  * setTo - the value you are writing to the attribute.
  * delete - deletes the temporary attribute from the graphic.
  * bar - the token bar to use instead of the named attribute. options["bar"] must be "bar1", "bar2", or "bar3".

A generic character is identified by a token which does not link any of its three bars yet still represents a character. If this is the case, when attempting to read that token's attributes, attrValue() will first attempt to find the attribute within a [Text Hash](https://github.com/kyleady/Roll20-Rogue-Trader-API/wiki/TextHash.js) within the GM Notes of the token. When writing to this token's attributes, it will write to the [Text Hash](https://github.com/kyleady/Roll20-Rogue-Trader-API/wiki/TextHash.js), leaving the character sheet untouched. This only applies to current values. Any attempt to read or write to the max value of a generic character will be directed to the character sheet.

If, for some reason, you specify a graphicid that represents a character different from the characterid, it will default to the graphicid.

Example uses:  
`attrValue("Profit Factor");` would return the current value of the only Profit Factor attribute in the Campaign. It does not matter where it is.

`attrValue("Insanity", {characterid: character.id, max: true});` would return the character's max Insanity.

`attrValue("Unnatural S", {graphicid: graphic.id, setTo: 2});` would set the Unnatural S of the character who represents the graphic to 2. The function will return the result of 2.

`attrValue("Wounds", {graphicid: graphic.id, bar: "bar3"});` would return the current value of the graphic's third bar, even if it has nothing to do with Wounds.

## Requirements
* [TextHash.js](https://github.com/kyleady/Roll20-Rogue-Trader-API/wiki/TextHash.js)
* [Whisper.js](https://github.com/kyleady/Roll20-Rogue-Trader-API/wiki/Whisper.js)