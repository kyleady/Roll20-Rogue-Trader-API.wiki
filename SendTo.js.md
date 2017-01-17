## Purpose

In the case where there are a large number of maps, it can be inconvenient to drag the current page marker to the specific map you want. These commands allow manipulation of the current page and specific player pages from the chat window.

## Usage

**!Send To \<map\> [ | \<player\>]** (GM only)  

* map is used to find one specific map to send the players to. If there is more than one possible matching map, multiple suggestions will be offered and no players will be moved.
* player is used to find one specific player to send. If there is more than one possible matching player, multiple suggestions will be offered and no players will be moved. If no player input is given, the whole party will be moved. The player keyword will also be used to search through characters controlled by just one player. You can therefore specify players by their _displayname or their character's name.

Sends the specified player (or the main party) to the specified map. 

If the main party is moved, players that are on a specific player page will not be moved. They must be returned to the party before they will move with the party. Note that setting the player specific page and the current player page as the same page is not returning the player to the main party. You must either drag the player icon onto the current player page bookmark or you must use the **!Return** API Command.

If multiple maps have the exact same name even with capitalization and spacing, **!SendTo** will not be able to distinguish between the two. Please add an extra space at the end of one of them so that it can be certain it is sending the player to the right map.

If multiple players have the exact same name, even with capitalization and spacing, **!SendTo** will not be able to distinguish between the two. Please ask one of your players to add an extra space at the end of one of their _displaynames so that it can be certain it is sending the right player away.

In the unlikely case where one player has the same exact name as another player's character (Frank is playing Orky while Dan is playing Frank) the API command will default to the player over the character. For example, **!sendTo Town | frank** would ask you to specify between Frank and Dan. However, **!sendTo Town|Frank** would send the player Frank to town and not Dan, who is the owner of the character Frank.

Unfortunately this API Command is unable to move the GM's view. Your player specific page icon will move, but you will never have your map forcibly changed.

Usage example: Pretend Frank is playing Orky. The main party is at "Darkholm's Caste Gate" and wants to go into "Darkholm Castle". Frank wants to have Orky explore the "Darkholm's Sewers". The command **!sendto dark sewer | ork**, depending on your other maps and players, would probably be specific enough to send Frank to the map "Darkholm's Sewers". If you next use **!sendto Darkholm Castle**, it would send the rest of the party to the page "Darkholm Castle" since it was an exact name match.

**!Return [\<player\>]**  (GM only)

* player is used to find one specific player to return to the main party. If there is more than one possible matching player, multiple suggestions will be offered and no players will be returned. If no player input is given, every player will be returned to the main party. The player keyword will also be used to search through characters controlled by just one player. You can therefore specify players by their _displayname or their character's name.

Returns the specified player (or every player) to the main party, marked by the current player page.

If multiple players have the exact same name even with capitalization and spacing, **!Return** will not be able to distinguish between the two. Please ask one of them to add an extra space at the end of one of their _displaynames so that it can be certain it is returning the right player.

In the unlikely case where one player has the same exact name as another player's character (Frank is playing Orky while Dan is playing Frank) and both of these character's are away from the main party, the API command will default to the player over the character. For example, **!return frank** would ask you to specify between Frank and Dan. However, **!return Frank** would return just Frank and not Dan, who is the owner of the character Frank.

Unfortunately this API Command is unable to move the GM's view. Your player specific page icon will disappear, but you will never have your map forcibly changed.

## Requirements

* [CentralInput.js](https://github.com/kyleady/Roll20-Rogue-Trader-API/wiki/CentralInput.js)
* [MatchingObjs.js](https://github.com/kyleady/Roll20-Rogue-Trader-API/wiki/MatchingObjs.js)
* [Whisper.js](https://github.com/kyleady/Roll20-Rogue-Trader-API/wiki/Whisper.js)

## Future Work

\-
