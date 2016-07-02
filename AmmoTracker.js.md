## Purpose

The original aim of this code was to automatically keep track of weapon ammunition. It has since evolved to the point where it parses the text of weapon handouts, utilizing the weapons stats and special abilities. Further, it opens the firing character's character sheet, searching the text for any relevant Talents and Traits. The function first rolls to hit. If the character hits, the weapon rolls its damage. AmmoTracker.js currently supports Ranged Weapons, Melee Weapons, and certain Psychic Attacks.

## Usage

**!Fire \<weapon name>[;\<modifier>][;\<rate of fire>][;\<effective psy rating>][;\<special abilities>][;\<special ammunition>]**  
   Currently the Ammo Tracker accepts the following inputs
* <weapon name> - The exact name of the handout which details the weapon. The name is case sensitive. If there are multiple handouts with the same exact name, it will default to the first one that that API finds.
* ; <modifier>
* ; <rate of fire>
* ; <effective psy rating>
* ; <special abilities>
* ; <special  ammunition>

## Requirements



## Future Work

