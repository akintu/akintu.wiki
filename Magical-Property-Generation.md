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

### Groupings of Bonus Tendencies

Most magical tendencies come in categories, not individual bonuses.  Things like *Fighter Bonuses* will be the tendency of equipment, which will include a number of stats to be more likely, such as Strength and Constitution.  When this happens, every member of that category has its weight adjusted by the amount specified.  

If there is overlap in two categories to be increased, the increase is added together for that stat before it is applied.  This will keep the weights from being multiplied to an unintended large number.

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

# List of Magical Properties

This will attempt to be an exhaustive list, but it is likely that I'll miss something or will not include very creative effects.  Please let me know if I missed a statistic, if you come up with an interesting property, or if the category I have (or haven't) applied to a statistic doesn't make sense.

This list will attempt to be alphabetical.

If a cost is not specified, it is 1 IP.  If no category is specified, there are no categories that include that property.  If a maximum is not specified, there is no hard cap on that bonus.  If the maximum is reached on all possible bonuses and IP remains to distribute, one property is discarded, the IP refunded, and another selection is attempted.

If something says "1H" it means that it is NOT doubled on a two-handed weapon.  If it does not say that, it is doubled on a two-handed weapon.  If something says "Weapon Only" or "Armor Only" it cannot exist on armor or weapons respectively.


- Ability Points (AP)
  - Weight: 4
  - Cost: 9 IP
  - Effect: +1 AP
  - Max: +5 AP
  - 1H

- Armor Penetration
  - Weight: 10
  - Cost: 2 IP
  - Effect: +0.50% Armor Penetration
  - Weapon Only

- Constitution
  - Weight: 10
  - Cost: 3 IP
  - Effect: +1 Constitution
  - Categories: Fighter Bonuses

- Carrying Capacity
  - Weight: 2
  - Effect: +2 lbs. carrying capacity
  - Categories: Wizard Bonuses
  - Armor Only

- Critical Hit Chance
  - Weight: 10
  - Effect: +0.50% Crit chance
  - Categories: Thief Bonuses, Critical Bonuses

- Critical Hit Magnitude
  - Weight: 7
  - Effect: +1% Critical Magnitude
  - Categories: Critical Bonuses

- Cunning
  - Weight: 10
  - Cost: 3 IP
  - Effect: +1 Cunning
  - Categories: Thief Bonuses

- Dexterity
  - Weight: 10
  - Cost: 3 IP
  - Effect: +1 Dexterity
  - Categories: Ranger Bonuses, Thief Bonuses

- Dodge
  - Weight: 10
  - Effect: +1 Dodge
  - Categories: Thief Bonuses

- Health Maximum
  - Weight: 20
  - Cost: 2 IP
  - Effect: +3 Max HP
  - Categories: Fighter Bonuses, Defenses

- Identification
  - Weight: 5
  - Effect: +1 on ability to identify
  - Armor Only

- Magic Resistance
  - Weight: 10
  - Effect: +1 Magic Resist
  - Categories: Wizard Bonuses, Defenses

- Mana Maximum
  - Weight: 12
  - Cost 3 IP
  - Effect: +2 Maximum Mana
  - Categories: Wizard Bonuses 

- Melee Accuracy
  - Weight: 10
  - Effect: +1 Melee Accuracy
  - Categories: Fighter Bonuses, Thief Bonuses, Accuracy Bonuses

- Might
  - Weight: 10
  - Effect: +1 Might
  - Categories: Fighter Bonuses, Ranger Bonuses

- Piety
  - Weight: 10
  - Cost: 3 IP
  - Effect: +1 Piety
  - Categories: Wizard Bonuses

- Potion Effectiveness
  - Weight: 10
  - Effect: +4% Potion Effectiveness

- Ranged Accuracy
  - Weight: 10
  - Effect: +1 Ranged Accuracy
  - Categories: Ranger Bonuses, Accuracy Bonuses

- Shopkeeper Bonus
  - Weight: 3
  - Cost: 2 IP
  - Effect: +0.50% better prices (sale/purchase)
  - Max: 20% 

- Sorcery
  - Weight: 10
  - Cost: 3 IP
  - Effect: +1 Sorcery
  - Categories: Wizard Bonuses

- Spellpower
  - Weight: 10
  - Effect: +1 Spellpower
  - Categories: Wizard Bonuses

- Strength
  - Weight: 10
  - Cost: 3 IP
  - Effect: +1 Strength
  - Categories: Fighter Bonuses, Ranger Bonuses

- Trap Avoidance
  - Weight: 10
  - Effect: +1 Trap Avoid
  - Categories: Thief Bonuses, Ranger Bonuses

# Work in Progress