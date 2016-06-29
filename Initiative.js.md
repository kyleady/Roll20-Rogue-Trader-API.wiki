## Purpose
Allows the Gm to quickly setup turn order before combat.

## Usage
**!Init**  
   Rolls D10+Ag Bonus for each selected character and D10+Detection Bonus for each selected starship. The function then plugs each roll into the turn tracker in descending numerical order. If a token already had their initiative listed on the turn tracker, the new roll will replace the old roll. The turn tracker will attempt to read the linked character sheets' bio and gmnotes for the following text.
   * >Paranoia<
   * >Lightning Reflexes<

The angle brackets limit the search results to finding Links to those Talents, rather than just finding those words in the character's backstory. If those Talents are found, their special rules will be accounted for in the initiative roll. Roll20 is currently unable to read character sheet and handout bios/gmnotes on the first attempt. The gm will be privately altered that the System was unable to read the character sheets. To solve this issue, just enter **!Init** a second time.

The initiative roll for each player controlled token will be publicly announced. Otherwise the initiative roll will be whispered to the gm. This keeps the Ag Bonus of the NPC private, as the actual roll is shown.

## Requirements
* The selected tokens must be linked to character sheets.
* The character sheets must either have a "Detection" Attribute or an "Ag" and "Unnatural Ag" Attribute. This system uses the [Black Crusade](https://www.fantasyflightgames.com/en/products/black-crusade/) method of calculating Unnatural Characteristics.

## Future Work
Add an alert if no valid tokens were selected so that the gm does not think that the system is processing when there was simply no valid work to do.