## Purpose

This is an API Command that allows users to view and edit their attributes. However, I cannot know the attributes that you intend to use in your personal campaign. This API Command currently allows players to view/edit all of their characters attributes with no corrections for spelling, capitalization, or spacing.


## Setup

Setup is not required, but is encouraged.

You can limit the attributes that players can access by making a list within `yourAttributes`.

    yourAttributes = ["WS", "BS", "S", "T", "Ag", "Per", "Wp", "Int", "Fel"];

You can correct for spelling, capitalization, spacing, and alternate names within `function correctAttributeName(name)`.

    function correctAttributeName(name){
      if(/^\s*(S|Str|Strength)\s*$/i.test(name)){
        name = S;
      }
      return name;
    }


The basic setup provided does not make use of the partyStat option. See below for the effects of the partyStat option.

My personal setup is contained within [StatRoll.js](https://github.com/kyleady/Roll20-Rogue-Trader-API/wiki/StatRoll.js). This is to keep it outside of the General Utility folder.


## Usage

#### ![max] attr \<attribute name\> \<operator\> [\<modifier sign\>] [\<modifier absolute value\>]
  * max will signal that we are working with the maximum of the attribute instead of its current value.
  * attribute name is the name of the attribute we are working with
  * operator is the type of operation we are doing on the attribute. See [NumberModifier.js](https://github.com/kyleady/Roll20-Rogue-Trader-API/wiki/NumberModifier.js).
  * modifier sign is the sign of the modifier, + or -.
  * modifier absolute value is the positive integer value of the modifier. It may also be the words current or max.

Allows players to view and edit their attributes by making use of statHandler().


Examples

**!attr WS ?+ 10** would privately report the selected characters' Weapon Skill attribute +10 to the user.

**!attr Int /= 2** would divide the selected characters' Intelligence attribute by two.

**!max attr S = current** would set the selected characters' max Strength equal to their current values.

#### statHandler(matches, msg, options)

* matches is an array of the matches delivered by CentralInput.
  * matches[0] is the same as msg.content, but is not used within this function.
  * matches[1] is whether or not the user is working with the max attribute (if == "max")
  * matches[2] is the exact name of the attribute
  * matches[3] is the text operator (as determined by [numModifier](https://github.com/kyleady/Roll20-Rogue-Trader-API/wiki/NumberModifier.js))
  * matches[4] is the sign of the modifier (optional)
  * matches[5] is the absolute value of the modifier. It may also be the word max or current. (optional)
* msg is the msg that came from the event `on("chat:message", function(msg){});`
* options allows for the following
  * options["show"] - a flag for whether or not any results or alerts will be shown. By default this will be true.
  * options["partyStat"] - a flag for whether or not the attribute is a globally unique attribute shared by the whole party (ie The attribute is not held by the selected character). By default this will be false.
  * option["bar"] - the name of the token bar we are using. Limited to bar1, bar2, and bar3.

statHandler() uses [eachCharacter()](https://github.com/kyleady/Roll20-Rogue-Trader-API/wiki/EachCharacter.js), applying the API Command to each selected character.

statHandler() uses [attrValue()](https://github.com/kyleady/Roll20-Rogue-Trader-API/wiki/AttributeValue.js), enabling local changes on generic characters.

If the operator contains a question mark, no edits will be made. The user will be privately informed of the attribute with the modifier.

If the operator contains an equals sign, the attribute will be modified. The user and the GM will be informed of the change. If options["partyStat"] is true, the change will be a public announcement.

If you attempt to set a temporary attribute in the graphic's gmnotes equal to its max value and there is no corresponding attribute on the character sheet, the temporary attribute will be deleted. This effectively resets the temporary attribute.

Note that players will not be alerted if the gm makes a change.

#### attrTable(name, current, max, options)

* *name* is the title of the table.
* *current* is the current value of the attribute being displayed in the table.
* *max* is the max value of the attribute being displayed in the table.
* *options* is an object storing all the additional options for the function
  * *options["color"]* is the color used for the Max and Current labels.

Outputs an HTML table as a string.

## Requirements
* [AttributeValue.js](https://github.com/kyleady/Roll20-Rogue-Trader-API/wiki/AttributeValue.js)
* [CanViewAttribute.js](https://github.com/kyleady/Roll20-Rogue-Trader-API/wiki/CanViewAttribute.js)
* [CentralInput.js](https://github.com/kyleady/Roll20-Rogue-Trader-API/wiki/CentralInput.js)
* [EachCharacter.js](https://github.com/kyleady/Roll20-Rogue-Trader-API/wiki/EachCharacter.js) 
* [GetLink.js](https://github.com/kyleady/Roll20-Rogue-Trader-API/wiki/GetLink.js)
* [NumberModifier.js](https://github.com/kyleady/Roll20-Rogue-Trader-API/wiki/NumberModifier.js)
* [TextHash.js](https://github.com/kyleady/Roll20-Rogue-Trader-API/wiki/TextHash.js)
* [Whisper.js](https://github.com/kyleady/Roll20-Rogue-Trader-API/wiki/Whisper.js)