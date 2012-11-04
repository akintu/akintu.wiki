# Overview

Items found in treasure chests and off of monsters have a chance to be magical.  The vast majority of equipment you will find beyond level 1/2 will be magical.  Every magical piece of equipment has a rating called Item Points that is hidden from the player but is used to roll for how many and how strong the magical properties on a weapon are.

Some magical properties are inherently more common than others.  For instance, +Max HP is more common than +AP.  However, some equipment has a [[bonus tendency]] of being more likely than normal to have a specific magical property.  

## IP Bonus Mechanics

Many pieces of equipment have a bonus or penalty to their Item points.  This will make equipment that is inherently more powerful have fewer IP to distribute by the game engine than equipment with wimpier base stats.  

If the IP of an item has been rolled by the game seed to be X, and the piece of equipment rolled has a IP bonus of -X or less, that piece of equipment found will not be magical at all.  If the IP of an item that has been rolled is a 0, then no amount of positive bonus IP will change that.  Otherwise, the IP will be adjusted by exactly X before the points are distributed (randomly) across the various possible statistics.

## Damage and DR Gradients

Weapons have a Damage Gradients and Armor has a Damage Reduction Gradient.  They will be listed as something like +1-2 (3 pts.) for weapons or +3% (2 pts.) for armor.  

What those two would mean is, if physical weapon damage is rolled for that weapon, there must be at least 3 pts of IP left.  If there is not, another bonus is selected.  If there are at least 3 pts left, that many points are deducted from the remaining IP to distribute and the minimum damage is increased by 1, and the maximum damage by 2.  For armor, a similar mechanism is used and the DR is increased by that amount.

## Bonus Tendency Mechanics

If an item has a +X% bonus to tendency of getting magical property Y, and Y has a normal rate of selection of Z%, the chance that Y is selected as a magical property is (Z * (100 + X)%).  So if Z is 5%, and X is 100% the chance of that magical property being selected is (5% * (100 + 100)%) = 10%.

However the math is slightly more complicated because you can have multiple magical property tendencies on a piece of equipment.  To compensate, all magical properties have a weight instead of a flat percentage.  It is this weight that is increased by X%, and the RNG rolls across all of the weights to determine which property is selected.

## Magical Property Selection Mechanics

So each property has a weight.  The amount granted by each property is predetermined but for two-handed weapons may be doubled.  

Some magical properties have an IP cost that is greater than 1 point.  That is, there must be at least X points left to distribute in order for that property to be chosen.  If there are that many points left, that is how many points are deducted in order to get that property.  AP, Weapon Base Damage, and Damage Resistance are three examples of properties that require more than 1 IP to upgrade.

Each item also has a max number of different properties that it can contain.  This is determined by the IP score it has.  This keeps the items from nearly always having a large number of really tiny bonuses that are hard to keep track of.  The max limit is 5 properties, but beneath that is determined by the amount of IP after IP bonus is applied.

### Max Magical Properties

- IP Score of 0 or less: Non-magical item rolled
- IP Score of 4 or less: 1 magical property
- IP Score of 9 or less: at most 2 magical properties
- IP Score of 16 or less: at most 3 magical properties
- IP Score of 25 or less: at most 4 magical properties
- IP Score of 26 or more: at most 5 magical properties

# Work in progress


