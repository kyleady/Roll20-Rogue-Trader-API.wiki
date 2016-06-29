## Purpose
Allows the players and gm to swiftly search through a large handout and character library from the chat window.

Allows the GM to publicly display a link to a handout or character sheet.

Gives a function that can find a specific handout or character sheet and output a link to it. This particular function is referenced by many other scripts in this repository, as they use the API to generate handouts and character sheets with links to one another.

## Usage
**!Find <text>**  
   Searches through every handout and character sheet to see if the text can be found in the title. The case is insensitive. Word order does not matter, but every word must be found. If the user entered "!Find cat dog" they would receive a link to the character titled "Dogcat", but this would not deliver links to the handouts "Cats" or "Dogs". The **!Find** function privately whispers the first five results to the player. If there are more than five results, a "More" button is offered to the player. The "More" button enters the **!More** command when they press the button. (Players and GM).

**!More**  
   Whispers the next five search results to the user from their most recent search along with an additional "More" button. The search results are numbered so that they know how far down the list they are. If no more search results are left, the user will be informed and the "More" button will not be given. Search results are stored for the most recent search of each player. Therefore the searches of different players will not interfere with one another, but a new search by the same player will erase their previous search, even if they click the "More" button from a previous search. (Players and GM).

**!Link**  
   Allows the GM to publicly provide a link to a handout or character sheet. This is for a gm wishes to reference a document but does not wish to throw it on everyone's screen with the "Show to Players" button. The title must be exact, including capitalization.

**GetLink(Name,Link)**  
   A function (and not an api command) that converts your input directly into a hyperlink. If the Link input is left blank, the function searches the titles of your handouts and character sheets for an exact match to the Name input. If there are multiple matches, the function will link to the first match. If no matches are found, it will instead return the string "[Name]", so that a Link can be made at a later time. If a Link is given in the input, the function will create a hyperlink with the text given in Name, and the link given in Link.

## Requirements
None. This script needs no prior setup in order to function, and it is useful in any [Roll20](www.Roll20.net) game.

## Future Work
No future work is planed at this time.