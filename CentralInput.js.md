## Purpose

A central point for API Commands. When an API Command is entered, the CentralInput will search every regex it has to find a match. If no match is found, it will warn the user that the API Command was not recognized and it will suggest viewing the handout titled !help.

## Usage

**CentralInput.addCMD(cmdregex, cmdaction, cmdpublic)**  
* cmdregex is the regex of the API Command. This must be a RegExp, not a string.
* cmdregex is the function that runs when the regex matches. It will be fed matches and msg.
  * matches is determined by the cmdregex. `matches = msg.content.match(cmdregex)`
  * msg is the msg delivered with the API Command, giving you access to msg.playerid, msg.selected, and more.
* cmdpublic is an optional flag to allow players to run the command. This flag defaults to false.

Be sure CentralInput has been defined before using this CMD. To be safe, I recommend placing this command within  
`on("ready", function(){});`

Example

    function ExampleCMD(matches, msg){
      log(matches)
      log(msg)
    }
    
    on("ready", function(){
      CentralInput.addCMD(/^!\s*example\s*cmd\s*(\d+)\s*(?:(\w+))?\s*$/, ExampleCMD);
    });

**encodeURIFixed(str)**

Expanded off of encodeURIComponent() but also encodes the characters `')(*`.

Can be decoded with decodeURIComponent().

I suggest using this when placing an API Command in a button as some un-encoded characters can break the API Button. 

Example

    var suggestion = "Find Tactics(Assault Doctrine)[2]";
    suggestion = encodeURIFixed(suggestion);
    suggestion = "!{URIFixed}" + suggestion;
    announce("[Tactics](" + suggestion + "));

**CentralInput.input(msg)**  

This method is only meant to be used within CentralInput.js.

It, however, is beneficial to detail what it does.

If the msg.content begins with "!{URIFixed}" it will remove the URIFixed and use decodeURIComponent on the rest of the msg.content.

It will next loop through every cmd that as added with CentralInput.addCMD().

The method will check if playerIsGM(msg.playerid) or if the cmd is public.

If, for some reason, multiple cmds match the msg.content, each cmdaction will be run. The GM should be watchful for this and correct it.

If no valid matches are found, the user will receive a whisper suggesting that they view the handout !help. It is suggested that you keep a list of all your API Commands there. 

## Requirements

* [Whisper.js](https://github.com/kyleady/Roll20-Rogue-Trader-API/wiki/Whisper.js)