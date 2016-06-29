## Purpose
Allows the Gm to quickly setup turn order before combat.

## Usage
**!Init**  
   Rolls D10+Ag Bonus for each character and D10+Detection Bonus for each starship. The function then plugs each roll into the turn tracker in descending numerical order. If a token already had their initiative listed on the turn tracker, the new roll will replace the old roll. The turn tracker will attempt to read the linked character sheets' bio and gm notes for the following text.
   * >Paranoia<
   * >Lightning Reflexes<

The angle brackets limit the search results to finding Links to those Talents, rather than just finding those words in the character's backstory. If those Talents are found, their special rules will be accounted for in the initiative roll. Roll20 is unable to read character sheet and handout bios/gmnotes on the first attempt. The gm will be privately altered that the System was unable to read the character sheets. To solve this issue, just enter **!Init** a second time.

## Requirements
* The selected tokens must be linked to character sheets
* The character sheets must either have a "Detection" Attribute or an "Ag" and "Unnatural Ag" Attribute. This system uses the [Black Crusade](https://www.fantasyflightgames.com/en/products/black-crusade/) method of calculating Unnatural Characteristics.

## Future Work
Though no future work is planned at this time.