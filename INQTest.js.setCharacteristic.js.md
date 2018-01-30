## Purpose

Determines which Characteristic a user intends to test against. Users should not be expected to get spacing, dashes, capitalization, and alternate names perfectly right. This method tries to account for similar inputs.

## Usage

#### INQTest.prototype.setCharacteristic(user_input)

*user_input* is a string. That string is compared to each option in the [INQTest.js.characteristics.js](https://github.com/kyleady/Roll20-Rogue-Trader-API/wiki/INQTest.js.characteristics.js) array. This is done so by converting each of the options into a RegExp through toRegex.js.

If a match is found, the proper name for the Characteristic will be saved to `this.Characteristic`, it will save if it is a Party Stat to `this.PartyStat`, and the method will return `true`.

If no match is found, the method will return `false`.