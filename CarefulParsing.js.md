## Purpose

I am unable to maintain absolute control of all strings that will be parsed by [JSON.parse()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/JSON/parse). This function gives the current gm a warning if something failed to parse instead of erroring out the API. 

## Usage

#### carefulParse(str)

If *JSON.parse(str)* works without error, it will return *JSON.parse(str)*. Otherwise it will catch the error, warn the current GM, and log the string.

## Requirements

\-