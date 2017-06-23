## Purpose

Functions for finding Roll20 objects by keywords and custom criteria, returning them as an array. The other function attempts to trim the results to exact matches.

## Usage

**matchingObjs(types, keywords, additionalCriteria)**  
* types can either be one Roll20Object type or an array of object types, such as "handout" or ["player", "character"].
* keywords is an array of strings used to find the objects of the chosen type. For example, ["cat", "dog"].
* additionalCriteria is an optional function which should take a possible matching object as an input, returning true if it is a true match and false if it is not.

Keywords searches the object's name (or player's _displayname). If an object does not have a name, such as a path or jukebox track, the keywords cannot be used to narrow down the results.

Each keyword must be found somewhere in the object's name. The matching is not ordered and it is not case sensitive. ["cat", "dog"] would return an object named "DogCat" but not the objects "dog" or "cat".

Example

    var results = matchingObjs("character", ["cat", "dog"], function(possibleMatch){
      return possibleMatch.get("controlledby") == "all";
    });


**trimToPerfectMatches(objs, phrase)**  
* objs is an array of objects, often the results from `matchingObjs()`
* phrase is a single string, often the keywords that were input into `matchingObjs()` before they were split into an array.

If any objects with a Name (or _displayname for players) that exactly matches the phrase, only an array of those exact matches will be returned. If none of the objects are an exact match, the original objs array will be returned unmodified.

Example

    var Phrase = "cat dog";
    var results = matchingObjs("character", Phrase.split(" "), function(possibleMatch){
      return possibleMatch.get("controlledby") == "all";
    });
    
    results = trimToPerfectMatches(results, Phrase);

If the character "DogCat" existed, it would be returned in the results from the matchingObjs array. As long as there are no characters with the exact title "cat dog", "DogCat" would survive the trimToPerfectMatches().

**matchingAttrNames(graphicid, phrase)**
* graphicid is the id of the roll20 graphic that represents a character.
* phrase will be broken down into keywords for use in both **matchingObjs()** and **trimToPerfectMatches()**.

Returns an array of names of all of the attribute names that match the given phrase, including all of the temporary attributes stored in the graphic's gmnotes.

If one of the matches is an exact match to the phrase, the function will return an array only including the exact match.


## Requirements
\-