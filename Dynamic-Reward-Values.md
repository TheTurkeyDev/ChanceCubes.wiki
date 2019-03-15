As of Chance Cubes version 4.0.0, Rewards now have the ability to have dynamic values when creating a reward via the custom reward creation files. All json entries support the dynamic values, but not all rewards and parts of the rewards support runtime dynamic values and therefore some dynamic values may be calculated upon the reward load and not when its triggered.

How do I add Dynamic values?

First off Dynamic values are indified by "%%" preceeding and following the dynamic value contents.

Currently 2 types of dynamic values. One is a random value from a defined range, the other is a random value from a defined list.

For the defined range, this works with all value types with Integer and Float taking in their respective types while String and NBT Types work solely with integers. Boolean types will simply return true or false. The defined rage can be defined in one of two ways, with just an upper bound (exclusive) or both an upper (exclusive) and lower (inclusive) bound. Examples given below:

Without Dynamic Value:
`"delay":1`

With Dynamic Integer Value and only upper bound:
`"delay":"%%RND(5)%%" //Will produce a number from 0 - 4`

With Dynamic Integer Value and both upper and lower bound:
`"delay":"%%RND(1,5)%%" //Will produce a number from 1 - 4`

With Dynamic Float Value and only upper bound:
`"pitch":"%%RND(5.5)%%" //Will produce a number from 0.0 - 5.4999...`

With Dynamic Float Value and both upper and lower bound:
`"delay":"%%RND(1,5.5)%%" //Will produce a number from 1 - 5.499...`