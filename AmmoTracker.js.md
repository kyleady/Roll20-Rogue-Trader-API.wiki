## Purpose

The original aim of this code was to automatically keep track of weapon ammunition. It has since evolved to the point where it parses the text of weapon handouts, utilizing the weapon's stats and special abilities. Further, it opens the firing character's character sheet, searching the bio and gmnotes for any relevant Talents and Traits. The function first rolls to hit and displays the result. If the character hits, the system recognizes this and rolls the weapon damage. AmmoTracker.js currently supports Ranged Weapons, Melee Weapons, and certain Psychic Attacks (as long as the Psychic Weapons detail their damage in the handout).

## Usage

**!Fire \<weapon name>[;\<modifier>][;\<rate of fire>][;\<effective psy rating>][;\<special abilities>][;\<special ammunition>]**  
   Only the first input is necessary. Inputs must be in order. However, every input after the weapon name has a default value, meaning you can simply leave those entries blank. For example, making a Macro with the following **!Fire Sword;?{Modifiers|0};;;Frenzy** would allow the player to input a new Modifier to Hit every time they hit. Further, the last input - Frenzy, would remind the character that they have special rule Frenzy while wielding this weapon. The Rate of Fire was left blank, thus the weapon will use Single as its Rate of Fire. Notice that the last semi-colon for special ammunition was not included, as any input not specified falls to a default. Details for each input are as follows:
* **\<weapon name>** - The exact name of the handout which details the weapon. The name is case sensitive. If there are multiple handouts with the same exact name, it will default to the first one that the API finds.
* **; \<modifier>** - Numerical modifier to the Hit Roll. Melee Weapons roll with WS. Ranged Weapons roll with BS. Psychic Attacks are rolled with Wp. The formula utilizes the [Rogue Trader](https://www.fantasyflightgames.com/en/products/rogue-trader/) ruleset for determining the number of successes rolled.
* **; \<rate of fire>** - Which Rate of Fire is the character using? Keep in mind that Rate of Fire must be possible according to the Weapon's Handout. A single key word will be searched for, so additional information can be included such as "Semi(2)". Semi is the key word that AmmoTracker,js searches for. The 2 in the parenthesizes is there to remind the player how many shots will be fired when they fire on Semi-Auto. The [Black Crusade](https://www.fantasyflightgames.com/en/products/black-crusade/) ruleset was used for determining the number of hits and any additional modifiers on the roll to hit. The following key words are searched for:
  * **Single** - The default Rate of Fire. If no other key word is found, the Rate of Fire will default to Single. Valid for both Melee and Ranged Weapons. 
  * **Semi** - The keyword for Semi-Auto Burst. The Ranged Weapon must be capable of firing on Semi-Auto Burst.
  * **Full** - The keyword for Full Auto Burst. The Ranged Weapon must be capable of firing on Full Auto Burst.
  * **Swift** - The keyword for using the [Black Crusade](https://www.fantasyflightgames.com/en/products/black-crusade/) Swift Attack Talent. The firing character must have the text ">Swift Attack<" on their character sheet (the angle brackets indicate that Swift Attack is a link to information about Swift Attack, instead of being circumstantial text within the character's backstory).
  * **Lightning** - The keyword for using the [Black Crusade](https://www.fantasyflightgames.com/en/products/black-crusade/) Lightning Attack Talent. The firing character must have the text ">Lightning Attack<" on their character sheet (the angle brackets indicate that Lightning Attack is a link to information about Swift Attack, instead of being circumstantial text within the character's backstory).
* **; \<effective psy rating>** - The effective Psy Rating of the character after taking into consideration Fettered, Unfettered, Push, Talents, and circumstances. This is most easily accomplished with **?{Effective Psy Rating|@{selected|Psy Rating}}**. This gives the player a popup to input their Effective Psy Rating and it enters in the selected character's base Psy Rating as the default value.
* **; \<special abilities>** - These are special rules not included in the character sheet or the weapon's handout. Any Special Rules can be included here to remind players what makes this item unique, but the following special rules will be taken into account when rolling to hit and when calculating damage:
  * Accurate - Adds an additional D10 damage for 1 Success on the roll to hit. Adds 2D10 damage for 2+ Successes on the roll to hit. Single Rate of Fire only.
  * Storm - Multiplies the number of hits by two if the weapon hits.
  * Damage(\<x>) - Adds the flat damage bonus x to the damage of the weapon.
  * Pen(=\<x>) - Overwrites the normal penetration of the weapon with this new value x.
  * Pen(\<x>) - Adds the flat penetration bonus x to the penetration of the weapon.
  * Tearing - Adds an additional die (of the die type used) and informs Roll20 to drop the lowest die.
  * Flesh Render - Requires Tearing. Adds a second die (of the die type used) and informs Roll20 to drop the lowest two dice.
  * Mighty Shot - Adds +2 to the Damage of any Ranged Weapon.
  * Crushing Blow - Adds +2 to the Damage of any Melee Weapon.
  * Force - Adds the Psy Rating of the Character (entered in the Effective Psy Rating field) to both the Damage and the Penetration of the weapon.
  * Blast(\<x>) - Multiplies the number of Hits by x. The number in the Special Abilities field will overwrite any Blast that the weapon already posses. If x is of the form Blast(PR x \<x>), then Blast will account for the Effective Psy Rating in its calculation.
  * Proven(\<x>) - Deviates from standard rules for Proven as Roll20 does not have a simple formula to convert dice < x into x. Instead I have Roll20 reroll dice < x. This will, on average, be better than bumping dice less than x up to x (unless x is >= 6, which I have not seen).
  * Spray - Overwrites the number of Hits with the following formula: Math.ceil(Weapon Range/4) + D5
  * Frenzy - Does not search for the Talent Frenzy! Instead it applies the Strength Bonus of Frenzy only if the character has a red dot status marker on their token (denoting that they are currently under the effects of Frenzy, even if they do not have the Talent).
  * Fist - Not included in any of the FFG Rulesets, it is the Keyword for the ability that Power Fists and Thunder Hammers have. It doubles the effective Strength Bonus when calculating Melee Weapon Damage
  
* **; \<special  ammunition>** - The exact name of the Special Ammunition loaded into the weapon. The Special Ammunition grants all of its Special Abilities to the Weapon when used. For weapons with a Fire Selector, ?{|Hellfire Rounds|Kraken Rounds} would designate a weapon that could fire with standard ammunition (a black input does not modify the weapon in any way), with Hellfire Rounds, or with Kraken Rounds.

When the weapon fires, it will report the name of the weapon, the Rate of Fire, the name of the special ammunition used (if special ammunition was used), and the shots remaining in the Clip (if the weapon has a clip). If the weapon has a clip, it will search for an Attribute named WeaponName + " Ammo" and reduce the number of shots available in the current clip. If that Attribute does not exist on that character, that Attribute would be created, and it assumes that the clip started out full. If there is not enough ammo in the clip to fire at the specified Rate of Fire, the user will be warned and the weapon will not fire. If the weapon was fired using special ammunition, it assumes that the character is using a Fire Selector and thus keeps track of the special ammunition separately with the variable WeaponName + "(" + SpecialAmmoName + ") Ammo". For example, firing an Astartes Godwyn Bolter on Semi-Auto Burst would search for the Character's Attribute named "Astartes Godwyn Bolter Ammo" and reduce the current value by 3. If Hellfire Rounds were designated as the special ammunition, it would instead search for the Character's Attribute named "Astartes Godwyn Bolter(Hellfire Rounds) Ammo" and reduce the current value by 3.

If there is enough ammunition to fire, the roll to hit is made. The output is in the form of a [roll template](https://wiki.roll20.net/Roll_Templates). The title is the characteristic being used and the name of the character making the to hit roll. The first entry is the number of successes, as per the rules in [Rogue Trader](https://www.fantasyflightgames.com/en/products/rogue-trader/). The second entry is the possible number of bonus successes due to Unnatural Characteristics, as per the rules in [Black Crusade](https://www.fantasyflightgames.com/en/products/black-crusade/). The third entry is the number of hits achieved.

If the roll to hit is successful, the system will immediately roll for the damage of the weapon. The output is in the form of a [roll template](https://wiki.roll20.net/Roll_Templates). The roll template's title is Damage and the character doing the Damage. The first entry is the Damage Rolled. The second entry is the Damage Type. The third entry is the Penetration Rolled. The fourth entry is the notes, listing all of the special rules the weapon has and all of the special rules added on in the special rules input section.

**!ParseTest \<weapon name>**
Allows the GM to test if the System interprets a weapon handout correctly. Searches for the named weapon in the handouts. If found, it will log() the following in the API console:
* Class
* Range
* Single
* Semi
* Full
* Damage
* D10s
* D5s
* Damage
* Pen
* Clip
* Reload
* Special

**!ResetAmmo**
Resets the ammunition to its maximum for every selected character. If nothing is selected, then it attempts to reset the ammunition of every single character in your library. Any Attributes that ends in " Ammo" will have its current value set to its max value. Note that it does not look up the Clip size of the weapon. Therefore, upgrades such as a Backpack Ammo Supply can be represented by editing the associated weapon's ammo Attribute's max value. 

## Requirements

* Characters must have "WS" and "Unnatural WS" Attributes in order to fire Melee Weapons.
* Characters must have "BS" and "Unnatural BS" Attributes in order to fire Ranged Weapons.
* Characters must have "Wp" and "Unnatural Wp" Attributes in order to fire Psychic Attacks.
* A Library of weapons, stored in individual handouts. The System will search for the following information inside the Handout:
  * Class - The text found after the first `"<strong>Class</strong>: "`, until the end of the line, will be recorded as the weapon's Class. The currently accepted classes are "Melee", "Ranged", "Thrown", and "Psychic". "Ranged" is the default if no known class is specified. This information is quite important to denote which characteristics are used, whether the Strength Bonus should be included in the Damage, is Rate of Fire needed, etc.
  * Range - The text found after the first `"<strong>Range</strong>: "`, until the end of the line, will be interpreted as the weapon's Range. If "PR" is found within the Range, it will mark the range as multiplied by the Effective Psy Rating of the character, and it will remove any occurrence of "PR" and " x " from the interpreted text. Next it will remove any occurrence of "m" from the interpreted text (usually standing for meters). Next it will search for "k" in the interpreted text. If found, it will remove any occurrence of "k" from the text and prepare to multiply the final result by 1000 (it assumes that the k in Range refers to kilometers). Currently Range is not used by AmmoTracker.js but it has code to find it in the event that Range is needed.
  * Rate of Fire - The text found after the first `"<strong>RoF</strong>: "`, until the end of the line, will be interpreted as the weapon's Rate of Fire. If nothing is found, it will search for `"<strong>Rate of Fire</strong>: "` instead. If the text up until the first "/" is exactly equal to "S" then the weapon is marked as able to fire on Single. If the text between that "/" and the next "/" is a number > 0, the weapon is marked as being able to fire on Semi with a maximum RoF equal to that number. If the text after the second "/" (up until the "<br>") is a number > 0, the weapon is marked as being able to fire on Full with a RoF equal to that number.
  * Damage - The text found after the first `"<strong>Damage</strong>: "`, until the end of the line, will be interpreted as the weapon's Damage. If nothing is found, it will search for `"<strong>Dam</strong>: "` instead. Within the weapon's Damage, the System will search for the following.
    * Number of D5s - The number found between the start and the first occurrence of "D5" is recorded as the number of D5s this weapon rolls at base. If "D5" is not found or the number is invalid, it will default to 0 D5s. Currently there is no support for PR x D5. By default, the number of D5s is 0.
    * Number of D10s - The number found between the start and the first occurrence of "D10" is recorded as the number of D10s this weapon rolls at base. If "D10" is not found, or the number is invalid, it will default to 0 D10s. An occurrence of "PR" in this region marks the number of D10s as being multiplied by the character's Psy Rating. Occurrences of "PR" and " x " are removed before testing if the interpreted text is a number. By default, the Number of D10s is 0.
    * Damage Base - The number found after "D10", or after "D5" if "D10 is not found", or from the beginning if neither was found, up until the Damage Type, or the end of the line, is recorded as the base damage of the weapon. An occurrence of "PR" in this region marks the base damage as instead being equivalent to the character's Effective Psy Rating. By default, Damage Base is 0.
    * Damage Type - The text found in a link is marked as the weapon's Damage Type. If no link is found, it will treat the entire Damage formula as the Damage Type. If "E" is found, it will mark this weapon as an Energy. If "R" is found, it will mark this weapon as Rending. If "X" is found, it will mark this weapon as Explosive. Otherwise, it will mark this weapon as Impact. Please note that a weapon that does not have a link for damage, but does have PR in its damage formula, would be interpreted as Rending, even if it was marked with "X" or "I". This is due to the broad search it does when no link is found.
  * Penetration -  The text found after the first `"<strong>Penetration</strong>: "`, until the end of the line, will be interpreted as the weapon's Penetration. If nothing is found, it will search for `"<strong>Pen</strong>: "` instead. If "PR" is found, it will remove any occurrences of "PR" and " x " and mark the Penetration as being multiplied by the character's Effective Psy Rating. If the remaining text is a number, that number will be the weapon's Penetration. Otherwise it will default to 0 Penetration.
  * Clip - The text found after the first `"<strong>Clip</strong>: "`, until the end of the line, will be interpreted as the weapon's Clip. If the interpreted text is a number, that number will be stored as the weapon's maximum clip size. If no valid number is found, the weapon is assumed not to have a clip by default.
  * Reload - The text found after the first `"<strong>Reload</strong>: "`, until the end of the line, will be recorded as the weapon's Reload. This code is not currently used, but could be utilized at a later time.
  * Special - The text found after the first `"<strong>Special</strong>: "`, until the end of the line, will be interpreted as the weapon's Qualities and Special Rules. This section will be searched for mentions of Qualities, Talents, and Traits, as mentioned above. When Special Ammunition is used, the System will open up that Special Ammunition's Handout, but it will ONLY search for that ammunition's special rules.

## Future Work
!ResetAmmo should be replaced with !AmmoReset for syntax consistency.

!Ammo [\<weapon name>] should be added to whisper to the player the current number of shots remaining for each weapon (or the specified weapon).

!AmmoClear should delete every attribute that ends with " Ammo" for each selected character. In [Deathwatch](https://www.fantasyflightgames.com/en/products/deathwatch/), characters often rent a weapon only for the duration of a mission. Their list of ammo attributes could grow quite long, especially with all of the combinations of Special Ammunition. This cluttered list would make the proposed !Ammo command less useful.

Narrowing down the valid field for Damage Type to after Damage Base would avoid rare bug where Explosive and Impact attacks that scale off of Psy Rating being interpreted as Rending Damage Type when no link to the meaning of the damage type is included.

Allowing the Damage Base to scale off of Psy Rating instead of having Psy Rating replace the Damage Base. For example, **Damage**: D10 + PR x 2 E.
