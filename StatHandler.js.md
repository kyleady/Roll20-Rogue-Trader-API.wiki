## Purpose

This is intended to be an API Command that allows users to view and edit their attributes. However, I cannot know the attributes that you intend to use in your personal campaign. You will have to create the regex yourself and are recommended to add it to [CentralInput](https://github.com/kyleady/Roll20-Rogue-Trader-API/wiki/CentralInput.js).

## Setup

Determine the list of attributes you would like players to have API access to. Add the function to the CentralInput object.

You are encouraged to use the following for attributes players can view/edit on their characters.

    on("ready", function(){
      var attributeList = [

        //your attributes here

      ];
      var regex = "!"
      regex += "\s*(|max)";
      regex += "\s*(";
      _.each(attributeList, function(attr){
        regex += attr;
        regex += "|"
      });
      regex = regex.replace(/|$/,"");
      regex += ")";
      regex += "\s*" + numModifier.regexStr();
      regex += "\s*(\d*|max|current)";
      regex += "\s*$";

      var re = RegExp(regex, "i");

      CentralInput.addCMD(re, function(matches, msg){
        //input a function here to be sure the spelling, capitalization, and spacing
        //of the attribute is exactly right. Players will try many variations.
        //matches[2] = correctAttributeName(matches[2]);
        statHandler(matches, msg);
      }, true);
    });

The same can be done for party stats, making the following change.
`statHandler(matches, msg, {partyStat: true});`


My personal setup is contained within StatRoll.js to keep it outside of the General Utility folder.


## Usage

**statHandler(matches, msg, options)**

* matches is an array of the matches delivered by CentralInput.
  * matches[0] is the same as msg.content, but is not used within this function.
  * matches[1] is whether or not the user is working with the max attribute (if == "max")
  * matches[2] is the exact name of the attribute
  * matches[3] is the text operator (as determined by [numModifier](https://github.com/kyleady/Roll20-Rogue-Trader-API/wiki/NumberModifier.js))
  * matches[4] is the sign of the modifier (optional)
  * matches[5] is the absolute value of the modifier (optional)
* msg is the msg that came from the event `on("chat:message", function(msg){});`
* options allows for the following
  * options["show"] - a flag for whether or not any results or alerts will be shown. By default this will be true.
  * options["partyStat"] - a flag for whether or not the attribute is shared by the whole party (ie The attribute is not on the selected character). By default this will be false.

statHandler() uses [eachCharacter()](https://github.com/kyleady/Roll20-Rogue-Trader-API/wiki/EachCharacter.js), applying the API Command to each selected character.

statHandler() uses [attrValue()](https://github.com/kyleady/Roll20-Rogue-Trader-API/wiki/AttributeValue.js), enabling local changes on generic characters.

If the operator contains a question mark, no edits will be made. The user will be privately informed of the attribute with the modifier.

If the operator contains an equals sign, the attribute will be modified. The user and the GM will be informed of the change. If options["partyStat"] is true, the change will be a public announcement.

Note that players will not be alerted if the gm makes a change.

Examples

**!WS ?+ 10** would privately report the selected characters' Weapon Skill attribute +10 to the user.

**!Int /= 2** would divide the selected characters' Intelligence attribute by two.

**!max S = current** would set the selected characters' max Strength equal to their current values.

## Requirements
* [AttributeValue.js](https://github.com/kyleady/Roll20-Rogue-Trader-API/wiki/AttributeValue.js)
* [CanViewAttribute.js](https://github.com/kyleady/Roll20-Rogue-Trader-API/wiki/CanViewAttribute.js)
* [CentralInput.js](https://github.com/kyleady/Roll20-Rogue-Trader-API/wiki/CentralInput.js) (recommended)
* [EachCharacter.js](https://github.com/kyleady/Roll20-Rogue-Trader-API/wiki/EachCharacter.js) 
* [GetLink.js](https://github.com/kyleady/Roll20-Rogue-Trader-API/wiki/GetLink.js) (recommended)
* [NumberModifier.js](https://github.com/kyleady/Roll20-Rogue-Trader-API/wiki/NumberModifier.js)
* [TextHash.js](https://github.com/kyleady/Roll20-Rogue-Trader-API/wiki/TextHash.js)
* [Whisper.js](https://github.com/kyleady/Roll20-Rogue-Trader-API/wiki/Whisper.js)