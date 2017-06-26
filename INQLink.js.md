## Purpose

The INQLink was made to organize all the details of a list's item into an object.

## Usage

#### new INQLink(str)

When creating a new INQ Link you will often want to parse an HTML Link. INQLink will hand off the job of parsing the HTML Link to [INQLinkParser.js](https://github.com/kyleady/Roll20-Rogue-Trader-API/wiki/INQLinkParser.js), resulting in a complete INQLink.

Example

    var str = "Scholastic Lore(Philosophy, Numerology)+20";
    var inqlink = new INQLink(str);
    log(inqlink)
    /*
    inqlink = {
      Name = "Scholastic Lore",
      Bonus = 20,
      Quantity = 0,
      Groups = ["Philosophy", "Numerology"]
    }
    */

#### INQLink.prototype.toNote()

Outputs the INQLink as an HTML link.

Example

    var inqlink = INQLink();
    inqlink.Name = "Scholastic Lore";
    inqlink.Bonus = 20;
    inqlink.Quantity = 0;
    inqlink.Groups = ["Philosophy", "Numerology"];
    log(inqlink.toNote())
    //if GetLink() was not able to find a link to Scholastic Lore
    //the output would be
    //"Scholastic Lore(Philosophy, Numerology)+20"
    
#### INQLink.prototype.valueOf()

When javascript attempts to convert the INQLink object into a primitive value using the valueOf() method, the toNote() method, as detailed above, will be called. This allows you to use `log("The word of the day is " + word + ".")` without even knowing if word is just a string or an INQLink object.

## Requirements

* [INQ Prototypes](https://github.com/kyleady/Roll20-Rogue-Trader-API/wiki/INQ-Prototypes.js)
* [GetLink.js](https://github.com/kyleady/Roll20-Rogue-Trader-API/wiki/GetLink.js)