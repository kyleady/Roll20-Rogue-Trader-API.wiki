## Purpose

The INQ Weapon was made to organize all of the details of a weapon into an accessible object, such as special rules, range, penetration, damage type, and more.

## Usage

#### new INQWeapon(weaponObj)

When creating a new weapon, you will often want to parse a Roll20 handout. INQWeapon will hand off the parsing job to [INQWeaponParser.js](https://github.com/kyleady/Roll20-Rogue-Trader-API/wiki/INQWeaponParser.js), resulting in a complete INQWeapon.

Example

    var weapon = getObj("handout", handoutid);
    var inqweapon = new INQWeapon(weapon);

If weapon is a string, [INQWeaponNoteParser.js](https://github.com/kyleady/Roll20-Rogue-Trader-API/wiki/INQWeaponNoteParser.js) will be used instead.

#### INQWeapon.prototype.has(quality)

Used to check if the INQWeapon has a specific Quality.

If the quality is not found, it will return undefined.

If the quality is found and it has no subgroups (see [INQLink.js](https://github.com/kyleady/Roll20-Rogue-Trader-API/wiki/INQLink.js)), it will return an object with the bonus of the item.  
`{Bonus: itemBonus}`

If the item is found and it does have subgroups, it will return an array of objects, each listing their individual Bonus and Name.  
`[{Name: itemName, Bonus: itemBonus}, ... ]`

Examples

    //suppose that an inqweapon has the quality Blast(5) and Tearing.
    //It was then given Special Ammo which gives it Blast(6).
    inqweapon.has("Blast");
    /*
    returns [
              {Name: "5", Bonus: 0},
              {Name: "6", Bonus: 0}
            ];
    */

    inqweapon.has("Tearing");
    //returns {Bonus: 0}

    inqweapon.has("Balanced")
    //returns undefined

#### INQWeapon.prototype.setSB(strBonus)

Adds in any benefits from the character's given strBonus to the weapon details.

  * Melee Weapons increase their base damage by the strBonus.
  * Melee Weapons with Fist increase their base damage by double the strBonus.
  * Range, dependent upon strBonus, will be calculated. (Most Thrown Weapons).

#### INQWeapon.prototype.setPR(effectivePR)

Adds in any benefits from the character's Effective Psy Rating to the weapon details.

  * Range, dependent upon effectivePR, will be calculated.
  * Damage, dependent upon effectivePR, will be calculated.
  * Penetration, dependent upon effectivePR, will be calculated. 
  * Rate of Fire, dependent upon effectivePR, will be calculated.
  * Qualities, dependent upon effectivePR, will be calculated.

#### INQWeapon.prototype.toAbility(inqcharacter, ammo, options)

  * inqcharacter is the character using the weapon, in the form of an [INQCharacter](https://github.com/kyleady/Roll20-Rogue-Trader-API/wiki/INQCharacter.js).
  * ammo is an array of Special Ammunition options that player can choose from when firing the weapon.
  * options allows the user to specify any extra details for making [TheAttack](https://github.com/kyleady/Roll20-Rogue-Trader-API/wiki/TheAttack)
    * options["custom"] alerts toAbility to include all the details of the weapon in the options hash as the weapon cannot be looked up later in a Roll20 handout.

Outputs the text for [TheAttack](https://github.com/kyleady/Roll20-Rogue-Trader-API/wiki/TheAttack) API Command for the given character using the weapon. This text is intended to be placed in a Roll20 character's Ability.

The following details are handled:

  * Modifier: If the weapon does not auto hit, a [Roll Query](https://wiki.roll20.net/Macros#Using_a_variable_with_a_Macro) will be given for a toHit modifier.
  * Rate of Fire: If the weapon has more than one Rate of Fire, a drop down [Roll Query](https://wiki.roll20.net/Macros#Using_a_variable_with_a_Macro) will be given to select one of the Rates of Fire that the weapon has and that the character can make. The following Rates of Fire can be included:
    * Single
    * Called Shot
    * Semi Auto
    * Full Auto
    * All Out Attack
    * Swift Attack
    * Lightning Attack
  * Effective Psy Rating: If the weapon is a Psychic Ability, a [Roll Query](https://wiki.roll20.net/Macros#Using_a_variable_with_a_Macro) will allow the player to specify their Effective Psy Rating.
  * Special Ammunition: If the ammo array exists and has more than one option, a drop down [Roll Query](https://wiki.roll20.net/Macros#Using_a_variable_with_a_Macro) will allow the player to specify the Special Ammunition they are using.
  * Maximal: If the weapon has the Maximal Special Rule, a [Roll Query](https://wiki.roll20.net/Macros#Using_a_variable_with_a_Macro) will ask the user if they want to "Use Maximal".

#### INQWeapon.prototype.toNote()

When a custom weapon has been constructed (most often for NPCs), there is no weapon to refer to. This function outputs a single line string that is meant to concisely detail the weapon on the NPC's Roll20 character sheet.

#### INQWeapon.prototype.valueOf()

When javascript attempts to convert the INQWeapon object into a primitive value using the valueOf() method, the toNote() method, as detailed above, will be called. This allows you to use log("My favorite weapon is the " + weapon + ".") without even knowing if weapon is just a string or an INQWeapon object.

## Requirements

* [Whisper.js](https://github.com/kyleady/Roll20-Rogue-Trader-API/wiki/Whisper.js)
* [INQ Prototypes](https://github.com/kyleady/Roll20-Rogue-Trader-API/wiki/INQ-Prototypes)
