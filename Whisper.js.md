## Purpose

Regularly throughout this project I have this System warning the user of mistakes or dangers, or the System simply informs the user what happened. This function is not only a central point to change the name of the System but also a shorthand for whispering to a specific player who isn't the GM.

Further, both the whisper and announce functions default to not being included in the chat log, trimming out all these non-RP announcements.

## Usage

**whisper(content, speakingTo, speakingAs, options)**  
* content is the string content of the whisper.
* speakingTo is the id of the player we are speaking to. If no player id is given, it will default to the GM.
* speakingAs is the string name of the voice that is speaking. If no speakingAs is given, it will default to "INQ", the System name.
* options is an object of options fed into sendChat. By default, noarchive is flagged as true.

The most common usage is the System whispering a result of their input to just one player. For example,  
`whisper("Please try again.", msg.playerid);`  
Is the same as  

    sendChat("INQ",
      "/w \"" + getObj("player", msg.playerid).get("_displayname") + "\" Please try again.",
      null, {noarchive: true});

**announce(content, speakingAs, options)**
* content is the string content of the public announcement.
* speakingAs is the string name of the voice that is speaking. If no speakingAs is given, it will default to "INQ", the System name.
* options is an object of options fed into sendChat. By default, noarchive is flagged as true.

The most common usage is announcing what the System is doing.  
`announce("A brand new day.");`  
Is the same as  
`sendChat("INQ", "A brand new day.", null, {noarchive: true});`

## Requirements

\-

## Future Work

\-
