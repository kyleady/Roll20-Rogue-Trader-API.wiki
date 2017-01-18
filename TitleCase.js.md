## Purpose

There is a .toLowerCase() and .toUpperCase() method in javascript for strings. However, it is missing .toTitleCase(). This extends the string prototype to include this method.

## Usage

**string.prototype.toTitleCase()**

Title first uses .toLowerCase() on the string. It then capitalizes the first letter of each word.

Example

    var string = "this is the TITLE"
    log(string.toTitleCase())
    //This Is The Title

## Requirements

\-