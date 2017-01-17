## Purpose

Handles converting msg.selected into a loop over every selected character. It also handles the fringe cases of players not selecting anything or GMs not selecting anything.

## Usage

**eachCharacter(msg, func)**  
* msg is the msg given by `on("chat:message", function(msg){});`. The whole message is needed so that eachCharacter() has access not only to msg.selected but msg.playerid as well.
* func is the function run on each character that was selected. Its inputs are character and graphic.

In the case where a player has nothing selected, this function will loop once over their [defaultCharacter()](https://github.com/kyleady/Roll20-Rogue-Trader-API/wiki/DefaultCharacter.js). Having the character, eachCharacter() will search the map the player is on for a token that represents the character. If it is not found on the player's map, it will search for a token that represents the character in the following locations  

1. The player's specific page (if it exists).  
2. The Campaign's playerpageid (the page of the main party).  
3. Anywhere, on any page.

If a matching graphic is still not found, it will warn the GM and skip over the character.

In the case where the GM has nothing selected, this function will loop over every single graphic on the GM's _lastpage (current page) that is on the object layer. This can be useful when the GM wants to roll Initiative for everyone on the map at once. You will want to subvert this when the GM is doing something dangerous, such as deleting the selected character.

If you would like to have the function loop over nothing, you can add `{_type: "unique"}` to msg.selected. This will allow func to still run while character and graphic remain undefined.

Example 1

    eachCharacter(msg, function(character, graphic){
      log(character)
      log(graphic)
    });

Example 2

    if(attribute == "Cohesion"){
      msg.selected = [{_type: "unique"}]; 
    }

    eachCharacter(msg, function(character, graphic){
      if(character != undefined){
        var output = attrValue(attribute, {characterid: character.id});
      } else {
        var output = attrValue(attribute);
      }
      whisper(output);
    });

## Requirements

* [Whisper.js](https://github.com/kyleady/Roll20-Rogue-Trader-API/wiki/Whisper.js)