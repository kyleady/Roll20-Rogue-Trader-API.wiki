## Purpose

Allows the GM to copy-paste the text of a character from a pdf into a handout. The GM can then use that text to convert them into a fleshed out character with links to their various abilities, all of their Attributes filled out, and a Macro setup for each of their weapons.

Currently Roll20 does not allow editing access to the default token. To circumvent this limitation, a token linked to the character sheet is created in the character creation map with bar1(green), bar2(blue), and bar3(red) used for (but not directly linked to) fatigue, fate, and wounds respectively. To quickly add the token in the character creation map as the default token, shift double-click it to open the linked character sheet. You can then add the default token by clicking 'Edit' and then 'Use Selected Token'.

It must be noted that this code is not user friendly. Users must be sure to follow the text formatting instructions carefully or the import will not work as desired. It could be avoided, but this simple chore encourages users to check the information that they are importing. The pdfs can mix lines together or skip content all together, and the code is unable to predict those copy-paste errors.

## Usage

**!Import \<character sheet name>**  
   Searches for the first character sheet with the designated name. The System next divides the text in the character bio (content in the gmnotes will be ignored and lost) and divides it by each line. Each line is expected to start with a label with all of the content coming after a colon. *Lines without a colon are ignored.* The label informs the System where the adjoined information belongs. The following is a list of currently recognized labels and are case-insensitive.
* 'stat' or 'stats' - Expects a list of numbers. The first nine words are used to set WS, BS, S, T, Ag, It, Pr, Wp, and Fe respectively. If less than nine are given, it defaults the rest to 0. For example `stat: 31 33 32 35 33 32 31 35 30`
* 'unnatural' or 'bonus' - Expects a list of numbers. The first nine words are used to set Unnatural WS, Unnatural BS, Unnatural S, Unnatural T, Unnatural Ag, Unnatural It, Unnatural Pr, Unnatural Wp, and Unnatural Fe. If less than nine are given, it defaults the rest to 0. FFG books record the total Characteristic Bonus (Characteristic/10 + Unnatural Characteristic), but I store only the benefits from Unnatural Characteristic in the respective Unnatural field. Therefore it calculates the Unntural Characteristic by subtracting Characteristic/10 from the number given in the book. An entry of 0 indicates that the Characteristic Bonus is not modified by anything Unnatural. For example `bonus: 0 0 4 4`
* 'move', 'movement', or 'speed' - Expects four numbers separated by forward slashes. The first four words are interpreted as the Half, Full, Charge, and Run movement rates respectively. Additional words are ignored. By default, movement rates are zero. For example `movement: 4/8/12/24`
* 'wounds' - Expects a single number. The first word is interpreted as the character's wounds. Additional words are ignored. For example `Wounds: 11`
* 'armour' - Expects numbers following locations. Words are divided by spaces, commas, parenthesis, and further colons. For example `Armour: Legs 8 Body 10 Arms 8, Head 6` The following locations are currently supported.
  * 'head'
  * 'body'
  * 'arms'
  * 'legs'
  * 'all'
* 'skill' or 'skills' - Expects a list of words. Words are divided by commas that are not within parenthesizes. The System attempts to make a link to the word before the parenthesizes (if any) or following number (if any). By default, Skills are empty. For example `skill: Scholastic Lore(Astronomy, Philosophy)+10, Awareness`
* 'talent' or 'talents' - Expects a list of words. Words are divided by commas that are not within parenthesizes. The System attempts to make a link to the word before the parenthesizes (if any). Currently will break up Talented(Pilot(Personal)) into two separate Talents: Talented and Pilot(Personal). Further, no link will be attempted on anything within the parenthesizes. By default Talents are empty. For example `talents: Talented(Awareness)`
* 'trait' or 'traits' - Expects a list of words. Words are divided by commas that are not within parenthesizes. The System attempts to make a link to the word before the parenthesizes (if any). Unnatural Characteristics with a multiplier and converted into an addition bonus. By default Traits are empty. For example `traits: Unnatural Strength(x2), Unnatural Toughness(+4), Flyer(4)`
* 'weapon' or 'weapons'


## Requirements

## Future Work