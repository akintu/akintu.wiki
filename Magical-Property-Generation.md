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

This list will attempt to be alphabetical, but some sections may be slightly out of order.  Additionally, I will try to put all "On-Hit" bonuses in the same section.

If a cost is not specified, it is 1 IP.  If no category is specified, there are no categories that include that property.  If a maximum is not specified, there is no hard cap on that bonus.  If the maximum is reached on all possible bonuses and IP remains to distribute, one property is discarded, the IP refunded, and another selection is attempted.

If something says "1H" it means that it is NOT doubled on a two-handed weapon.  If it does not say that, it is doubled on a two-handed weapon.  If something says "Weapon Only" or "Armor Only" it cannot exist on armor or weapons respectively.


- Ability Points (AP)
  - Weight: 4
  - Cost: 9 IP
  - Effect: +1 AP
  - Max: +5 AP
  - 1H

- All Accuracy
  - Weight: 10
  - Cost: 3 IP
  - Effect: +2 Melee and Ranged Accuracy
  - Armor Only

- Armor Penetration
  - Weight: 10
  - Cost: 2 IP
  - Effect: +0.50% Armor Penetration
  - Weapon Only

- Awareness
  - Weight: 10
  - Effect: +1 Awareness
  - Categories: Thief Bonuses, Ranger Bonuses
  - Armor Only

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

- Damage
  - Weight: 35
  - Cost: Varies
  - Effect: Varies

- Damage Reduction
  - Weight: 35
  - Cost: Varies
  - Effect: Varies

- Dexterity
  - Weight: 10
  - Cost: 3 IP
  - Effect: +1 Dexterity
  - Categories: Ranger Bonuses, Thief Bonuses

- Dodge
  - Weight: 10
  - Effect: +1 Dodge
  - Categories: Thief Bonuses

- Elemental Enhancement: Fire
  - Weight: 7
  - Effect: +1% all fire damage (any source)
  - Categories: Wizard Bonuses

- Elemental Enhancement: Cold
  - Weight: 7
  - Effect: +1% all cold damage (any source)
  - Categories: Wizard Bonuses

- Elemental Enhancement: Electric
  - Weight: 7
  - Effect: +1% all electric damage (any source)
  - Categories: Wizard Bonuses

- Elemental Enhancement: Poison
  - Weight: 5
  - Effect: +1% all poison damage (any source)
  - Categories: Wizard Bonuses, Thief Bonuses, Ranger Bonuses

- Elemental Enhancement: Shadow
  - Weight: 5
  - Effect: +1% all shadow damage (any source)
  - Categories: Wizard Bonuses, Thief Bonuses

- Elemental Enhancement: Divine
  - Weight: 4
  - Effect: +1% all divine damage (any source)
  - Categories: Wizard Bonuses

- Elemental Enhancement: Arcane
  - Weight: 7
  - Effect: +1% all arcane damage (any source)
  - Categories: Wizard Bonuses

- Elemental Damage: Fire
  - Weight: 10
  - Effect: +1-2 Fire damage
  - Cost: 2 pts.
  - Categories: Elemental Damage
  - Weapon Only
  - 1H

- Elemental Damage: Cold
  - Weight: 10
  - Effect: +1-2 Cold damage
  - Cost: 2 pts.
  - Categories: Elemental Damage
  - Weapon Only
  - 1H

- Elemental Damage: Electric
  - Weight: 10
  - Effect: +1-2 Electric Damage
  - Cost: 2 pts.
  - Categories: Elemental Damage
  - Weapon Only
  - 1H

- Elemental Damage: Poison
  - Weight: 10
  - Effect: +1-1 Poison Damage (no tolerance check)
  - Cost: 2 pts.
  - Categories: Elemental Damage
  - Weapon Only
  - 1H

- Elemental Damage: Divine
  - Weight: 5
  - Effect: +1-3 Divine Damage
  - Cost: 4 pts.
  - Categories: Elemental Damage
  - Weapon Only
  - 1H

- Elemental Damage: Shadow
  - Weight: 10
  - Effect: +1-2 Shadow Damage
  - Cost: 2 pts.
  - Categories: Elemental Damage
  - Weapon Only
  - 1H

- Elemental Damage: Arcane
  - Weight: 8
  - Effect: +1-2 Arcane Damage
  - Cost: 2 pts.
  - Categories: Elemental Damage, Wizard Bonuses
  - Weapon Only
  - 1H

- Elemental Resistance: Fire
  - Weight: 10
  - Effect: +1% Fire Resistance
  - Categories: Elemental Defense, Defense
  - Armor Only

- Elemental Resistance: Cold
  - Weight: 10
  - Effect: +1% Cold Resistance
  - Categories: Elemental Defense, Defense
  - Armor Only

- Elemental Resistance: Electric
  - Weight: 10
  - Effect: +1% Electric Resistance
  - Categories: Elemental Defense, Defense
  - Armor Only

- Elemental Resistance: Poison
  - Weight: 10
  - Effect: +1% Poison Resistance
  - Categories: Elemental Defense, Defense
  - Armor Only

- Elemental Resistance: Divine
  - Weight: 5
  - Effect: +1% Divine Resistance
  - Categories: Elemental Defense, Defense
  - Armor Only

- Elemental Resistance: Shadow
  - Weight: 10
  - Effect: +1% Shadow Resistance
  - Categories: Elemental Defense, Defense
  - Armor Only

- Elemental Resistance: Arcane
  - Weight: 5
  - Effect: +1% Arcane Resistance
  - Categories: Elemental Defense, Defense, Wizard Bonuses
  - Armor Only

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

- Mana on Impact
  - Weight: 8
  - Cost: 2 pts.
  - Effect: +1 MP recovered when hit.
  - Categories: Wizard Bonuses
  - Armor Only

- Melee Accuracy
  - Weight: 10
  - Effect: +1 Melee Accuracy
  - Categories: Fighter Bonuses, Thief Bonuses, Accuracy Bonuses

- Might
  - Weight: 10
  - Effect: +1 Might
  - Categories: Fighter Bonuses, Ranger Bonuses

- Movement Bonus
  - Weight: 2
  - Cost: 20 pts.
  - Effect: +1 Movement tile per movement (max 1)
  - Armor Only

- Piety
  - Weight: 10
  - Cost: 3 IP
  - Effect: +1 Piety
  - Categories: Wizard Bonuses

- Poison Tolerance
  - Weight: 10
  - Effect: +1 Poison Tolerance

- Potion Effectiveness
  - Weight: 10
  - Effect: +4% Potion Effectiveness

- Ranged Accuracy
  - Weight: 10
  - Effect: +1 Ranged Accuracy
  - Categories: Ranger Bonuses, Accuracy Bonuses

- Regeneration: Health
  - Weight: 6
  - Cost: 6 pts.
  - Effect: Regenerate 1 HP per turn in combat
  - Categories: Defenses

- Regeneration: Mana
  - Weight: 5
  - Cost: 7 pts.
  - Effect: Regenerate 1 MP per turn in combat
  - Categories: Wizard Bonuses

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

## On-Hit Bonuses (might not be exclusive)

- Acidic
  - Weight: 5
  - Cost: 2 pts.
  - Effect: +1% chance to reduce enemy DR by 10% for 4 turns (does not stack, increments by +1% chance)
  - Weapon Only
  - 1H

- Evil
  - Weight: 2
  - Cost: 10 pts.
  - Effect: Lower own HP by 8% of maximum (not below 1 HP) to deal +12 shadow damage. (Damage increments by +12)
  - Weapon Only
  - 1H

- Holy
  - Weight: 2
  - Cost: 10 pts.
  - Effect: 1% chance to deal 20 divine damage, reduce divine resistance by 20%, and then have a 50% chance to stun for 1 turn.  (+1% chance per increment. Divine resistance reduction is permanent but does not stack.) (max: 30%)
  - Weapon Only
  - 1H

- Ignite
  - Weight: 5
  - Cost: 7 pts.
  - Effect: +1-5 fire damage per turn for 3 turns. (+1-5 per increment) (does not stack)
  - Weapon Only
  - 1H

- Slowing
  - Weight: 5
  - Cost: 2 pts.
  - Effect: +1% chance to slow enemy movment by 50% for 2 turns. (does not stack)
  - Weapon Only
  - 1H

- Spellhunger
  - Weight: 5
  - Cost: 4 pts.
  - Effect: +1 Mana Destroyed on Hit
  - Weapon Only
  - 1H

- Stunning
  - Weight: 5
  - Cost: 5 pts.
  - Effect: +1% Chance to stun for 1 turn on hit.  (max 20%)
  - Weapon Only
  - 1H

- Minor Bleeding   
  - Weight: 5
  - Cost: 2 pts.
  - Effect: 1% chance to inflict 5% Current health bleeding per turn. (%chance increases by 1% per increment.)
  - Weapon Only
  - 1H

- Moderate Bleeding
  - Weight: 4
  - Cost: 5 pts.
  - Effect: 1% chance to inflict 10% current hp bleeding per turn. (% chance increases by 1% per increment.)
  - Weapon Only
  - 1H

- Serious Bleeding
  - Weight: 3
  - Cost: 11 pts.
  - Effect: 1% chance to inflict 15% current hp bleeding per turn.  (% chance increasees by 1% per increment.)
  - Weapon Only
  - 1H

- Health Steal
  - Weight: 5
  - Cost: 2 pts.
  - Effect: Recover 1 HP per hit (unless target is undead.)
  - Weapon Only
  - 1H
 
- Mana Steal
  - Weight: 5
  - Cost: 3 pts.
  - Effect: Recover 1 MP per hit (unless target has no mana.)
  - Weapon Only
  - 1H
 
- Toxic
  - Weight: 5
  - Cost: 3 pts.
  - Effect: Inflict 2-4 poison damage per turn and reduce attack power by 10% for 5 turns.  Poison Rating = 5 (does not stack) (+1 poison rating per increment.)
  - Weapon Only
  - 1H

- Weakening: Fire
  - Weight: 4
  - Effect: +1% chance to lower enemy Fire Resistance by 10% for 3 turns. (Increments by +1% chance)
  - Weapon Only
  - 1H

- Weakening: Cold
  - Weight: 4
  - Effect: +1% chance to lower enemy Cold Resistance by 10% for 3 turns. (Increments by +1% chance)
  - Weapon Only
  - 1H

- Weakening: Electric
  - Weight: 4
  - Effect: +1% chance to lower enemy Electric Resistance by 10% for 3 turns. (Increments by +1% chance)
  - Weapon Only
  - 1H

- Weakening: Poison
  - Weight: 4
  - Effect: +1% chance to lower enemy Poison Resistance by 10% for 3 turns. (Increments by +1% chance)
  - Weapon Only
  - 1H

- Weakening: Divine
  - Weight: 4
  - Effect: +1% chance to lower enemy Divine Resistance by 10% for 3 turns. (Increments by +1% chance)
  - Weapon Only
  - 1H

- Weakening: Shadow
  - Weight: 4
  - Effect: +1% chance to lower enemy Shadow Resistance by 10% for 3 turns. (Increments by +1% chance)
  - Weapon Only
  - 1H

- Weakening: Arcane
  - Weight: 4
  - Effect: +1% chance to lower enemy Arcane Resistance by 10% for 3 turns. (Increments by +1% chance)
  - Weapon Only
  - 1H
