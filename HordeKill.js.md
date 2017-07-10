## Purpose

When representing a Horde as a large number of tokens, it can be a pain to mark each individual token with an X. This API Command X's out the specified number of tokens who haven't already been X'ed out.

## Usage

#### !horde dam(age)? [#]

Puts the red X marking on up to the specified number of tokens who do not already have a red X on them.

If the API Command didn't get to X out all the tokens you told it to, it will give an API Button for X'ing out the leftovers. For example, suppose you have 9 tokens selected, 4 are X'ed out, and you input !hordeDamage 10. There would still be five more tokens to X out, so it would suggest !hordeDamage 5.

If a number is not included, it will use the Hits attribute for the number to X out. See [Damage](https://github.com/kyleady/Roll20-Rogue-Trader-API/wiki/Damage). The current value of the Hits attribute would then be reduced by the number of tokens X'ed out. It will then suggest continuing until the current value of Hits is equal to 0.


## Requirements

* [AttributeValue.js](https://github.com/kyleady/Roll20-Rogue-Trader-API/wiki/AttributeValue.js)
* [CentralInput.js](https://github.com/kyleady/Roll20-Rogue-Trader-API/wiki/CentralInput.js)
* [Whisper.js](https://github.com/kyleady/Roll20-Rogue-Trader-API/wiki/Whisper.js)