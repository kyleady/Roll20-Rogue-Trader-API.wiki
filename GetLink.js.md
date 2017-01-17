## Purpose

Gives a function that can find a specific handout or character sheet and output a link to it. This particular function is referenced by many other scripts in this repository, as they use the API to generate handouts and character sheets with links to one another.

##Usage

**GetLink(Name,Link)**  
A function that outputs an HTML hyperlink.

If the Link is not given, the function searches the titles of your handouts and character sheets for an exact match to the Name input. If there are multiple exact matches, the function will link to the first match. If no matches are found, it will instead return the string Name with no hyperlink.

If a Link is given in the input, the function will create a hyperlink with the text given by Name, and the link given by Link.

## Requirements
\-

## Future Work
\-