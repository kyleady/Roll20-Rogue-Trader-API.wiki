## Purpose

Allows the storage of objects of strings and the parsing of them. These be be spread over multiple lines and can be planted in the middle of text.

## Usage

**new Hash()**  
To parse a string hash into an object, create a new TextHash object.

    var str = "{prop1: \"a\", prop2: \"b\"}"
    var obj = new Hash(str);

**Hash.prototype.toString()**  
To output the hash object as a string use the .toString() method.

    var obj = new Hash();
    obj.prop1 = "a";
    obj.prop2 = "b";
    var str = obj.toString();

**Hash.prototype.itemRegex(options)**

options allow for the following
* options["text"] is a boolean if the output should be a string instead of a Regular Expression. By default this is false.
* options["flags"] are any flags you wish to add to the Regular Expression.

This is the regex for an individual property of the hash.

**Hash.prototype.Regex(options)**

options allow for the following
* options["text"] is a boolean if the output should be a string instead of a Regular Expression. By default this is false.
* options["flags"] are any flags you wish to add to the Regular Expression.

This is the regex for the entire hash.

## Requirements

\-