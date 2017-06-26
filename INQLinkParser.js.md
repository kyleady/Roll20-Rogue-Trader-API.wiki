## Purpose

The INQLinkParser was made to parse HTML link while gathering adjacent details.

## Usage

It is suggested that you do not use this prototype directly. Instead, let new INQLink() make use of it.

The link is in the following form

[opening HTML tag]link name[closing HTML tag][(link groups)][(x link quantity)][+link bonus]

* The opening and closing HTML tags are optional.
* The link name cannot contain the <>();+ characters. It may not begin with a comma, space, or dash.
* The link groups are optional. Individual group names may not contain the () characters. The first group name may not begin with an x. The groups are split into an array by commas.
* The link quantity is optional. It must be a positive integer.
* The link bonus is optional. It must be a positive integer.

## Requirements

* [INQ Prototypes](https://github.com/kyleady/Roll20-Rogue-Trader-API/wiki/INQ-Prototypes.js)