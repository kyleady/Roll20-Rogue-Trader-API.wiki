## Purpose

Gives a function that can find a specific handout or character sheet and output a link to it. This particular function is referenced by many other scripts in this repository, as they use the API to generate handouts and character sheets with links to one another.

## Usage

**GetLink(Name,Link)**  

A function that outputs an HTML hyperlink.

If the Link is not given, the function searches the titles of your handouts and character sheets for a close match to the Name input. Spaces and dashes are interchangeable. Capitalization does not matter.

If there are multiple matches, exact matches will be prioritized. If there are still multiple matches, the  function will link to the first match. If no matches are found, it will instead return the string Name with no hyperlink.

If a Link is given in the input, the function will create a hyperlink with the text given by Name, and the link given by Link.

## Requirements

* [MatchingObjs.js](https://github.com/kyleady/Roll20-Rogue-Trader-API/wiki/MatchingObjs.js)