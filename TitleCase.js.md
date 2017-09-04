## Purpose

There is a `String.prototype.toLowerCase()` and `String.prototype.toUpperCase()` method in javascript for strings. However, it is missing a `String.prototype.toTitleCase()` method. This extends the string prototype to include this method.

## Usage

#### String.prototype.toTitleCase(str)

Title first uses `String.prototype.toLowerCase()` on the string. It then capitalizes the first letter of each word.

Example

    var string = "this is the TITLE"
    log(string.toTitleCase())
    //This Is The Title

## Requirements

\-