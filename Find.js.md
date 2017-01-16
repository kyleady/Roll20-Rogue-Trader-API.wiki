## Purpose
Allows the players and gm to search through a large handout and character library from the chat window by keywords.

## Usage
**!Find <text>**  
   Searches through every handout and character sheet to see if the text can be found in the title. The case is insensitive. Word order does not matter, but every word must be found. If the user entered "!Find cat dog" they would receive a link to the character titled "Dogcat", but this would not deliver links to the handouts "Cats" or "Dogs". The **!Find** function privately whispers the first five results to the player. If there are more than five results, a "More" button is offered to the player. The "More" button enters the **!More** command when they press the button. (Players and GM).

**!More**  
   Whispers the next five search results to the user from their most recent search along with an additional "More" button. The search results are numbered so that they know how far down the list they are. If no more search results are left, the user will be informed and the "More" button will not be given. Search results are stored for the most recent search of each player. Therefore the searches of different players will not interfere with one another, but a new search by the same player will erase their previous search, even if they click the "More" button from a previous search. (Players and GM).

## Requirements
+ [MatchingObjs.js](https://github.com/kyleady/Roll20-Rogue-Trader-API/wiki/MatchingObjs.js)
+ [GetLink.js](https://github.com/kyleady/Roll20-Rogue-Trader-API/wiki/GetLink.js)
+ [Whisper.js](https://github.com/kyleady/Roll20-Rogue-Trader-API/wiki/Whisper.js)


## Future Work
\-