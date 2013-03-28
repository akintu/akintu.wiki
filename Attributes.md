# Overview
To be filled in

# List of Attributes

## Primary Statistics:

### [[Strength]]: 
- Increases physical damage with melee and ranged attacks (Excluding crossbows)
- Moderately increases chance to hit with melee attacks.
- Increases the amount of equipment you can carry/equip.

### [[Dexterity]]:
- Increases chance to hit with ranged attacks.
- Increases chance to evade attacks.
- Moderately increases chance to evade traps.
- Moderately increases chance to hit with melee attacks.

### [[Sorcery]]:
- Increases the power of all magical spells
- Allows for the identification and curse removal of magical potions.
- Enhances the effects of imbibed potions.
- Enhances the effects of magical rings and amulets equipped.
	
### [[Cunning]]:
- Increases the chance of landing critical hits.
- Increases the chance of detecting traps.
- Moderately increases the chance of evading traps.
- Grants a small amount of inherent armor penetration.
- Increases the selling price of items sold to shopkeeper and decreases the cost of items purchased as well.
- Increases the effectiveness of some Thief-primary abilities.
- Increases your Sneak rating. 

### [[Piety]]:
- Increases magic resistance.
- Increases available mana.
- Increases intuition which is used to protect yourself from traps.

### [[Constitution]]:
- Increases health points.
- Increases poison tolerance.

## Derived Statistics:

### [[Hit Points]] (HP): 
When you lose all HP, you die.  
- Increased by: [[Constitution]] (Heavily)

### [[Mana]] Points (MP): 
Used for casting spells.  
- Increased by: [[Piety]] (Heavily)

### Melee [[Accuracy]]: 
Rolled against enemy dodge rating to determine success on melee hits.
- Increased by: [[Strength]] (Moderately), [[Dexterity]] (Moderately)

### Ranged [[Accuracy]]: 
Rolled against enemy [[dodge]] rating to determine success on ranged hits.
- Increased by: [[Dexterity]] (Heavily)

### [[Might]]: 
Applied to most physical attacks with a modifier percent based on the weapon used and special ability used, if any.
- Increased by: [[Strength]] (Heavily)

### [Spellpower](https://github.com/basepi/akintu/wiki/Magical-resistance-&-Spellpower): 
Used to overcome [magic resistance](https://github.com/basepi/akintu/wiki/Magical-resistance-&-Spellpower) as well as strengthen the effect of your spells.
- Increased by: [[Sorcery]] (Heavily)

### [[Critical Hit]] Chance: 
Used to determine if an attack deals critical damage.  
- Increased by: [[Cunning]] (Heavily)

### [Magical Resistance](https://github.com/basepi/akintu/wiki/Magical-resistance-&-Spellpower): 
Used to resist the effects of some spells completely or to reduce damage from others.  Is compared against [Spellpower](https://github.com/basepi/akintu/wiki/Magical-resistance-&-Spellpower) to determine this.
- Increased by: [[Piety]] (Heavily)

### [[Poison Tolerance]]: 
Used to ignore the effects of a successful hit with a poisoned weapon and spells.
- Increased by: [[Constitution]] (Moderately)

### [[Dodge]] Rating: 
Rolled against physical attacks to determine if they are avoided completely.
- Increased by: [[Dexterity]] (Heavily)

### [[Trap Evade]]: 
Rolled against traps that are sprung to see if the effects can be dodged.
- Increased by: [[Dexterity]] (Moderately), [[Cunning]] (Moderately)

### [[Awareness]]: 
Used to determine if secret doors/treasure or traps can be seen on the real-time map.  Each secret door, secret treasure, or trap is rolled against once per player nearby.  If that roll is failed, the door/treasure cannot be found.
- Increased by: [[Cunning]] (Heavily)

### [[Intuition]]:
Similar to Awareness, it helps you discover traps without stepping on them.  If your intuition is higher than your awareness, it is used to detect traps instead of awareness.  Additionally intuition decreases the amount of damage that traps deal to you.

### [[Damage Resistance]] (DR%): 
Used against physical attacks to shave off a percentage of the damage dealt.  Magical weapons may ignore some or all of this via [[armor penetration]].  [[Cunning]] will also grant [[armor penetration]] reducing the effect of your DR.  Has a hard limit at 80% and cannot be reduced below 0%.
- Increased only by armor or defensive spells (potions?)

### [[Armor Penetration]]:
Used to negate enemy DR when encountered.  Magical weapons will frequently come with this property.
- Increased by [[Cunning]] (slightly), and magical weapons.

### [[Sneak]]:
Used when stealthing or magically invisible (and possibly silent) to avoid detection by monsters.
- Increased by [[Cunning]], and dark or magical equipment.

### [[Ability Points]] (AP): 
Used to perform actions and movement.  
- Increased by certain uncommon items
- Is capped with at a bonus amount of +25% (20 -> 25)

## Other Statistics

### Critical Multiplier:
Used upon dealing a critical hit.  Determines the amount of bonus critical damage by multiplying the damage you would have dealt (from all sources) by a set amount.
- Determined by the weapon type you are using
- Magical weapons may increase this amount further
- Some abilities and spells adjust your critical multiplier

### Force:
Used to determine the amount your [[might]] will contribute to your damage on a physical hit.
- Larger weapons tend to have greater force.
- Some abilities and spells modify the force of your attack.

### [[Armor Tolerance]]:
A fixed stat to your character class combination that determines what armor types you can wear without an AP penalty.
- Fighter-based classes can generally wear heavier armor.
- Cannot be changed.

### Size:
Only used by monsters.  Some abilities are affected by the size of the target monster.

### Critical Resistance:
Only used by monsters.  A small number of monsters (mostly boss monsters) will have a chance that your critical hit will be counted as a normal hit.  Undead monsters are often completely immune to critical hits.


***

Kyle:  I can see that you've put a ton of thought into this, so I hate to say this, but think I need to...  It seems way too complex to me.  For one thing, the complexity and interactions of many different attributes might be hard to balance.  For two, I think the most interesting combat systems are ones you can readily understand (and remember).

So here's a first pass on proposed changes.  It makes the system a little more stereotypical, but I think we can still iterate the system and make it unique, without making it so complex.
* Merge ranged and melee accuracy
* Merge +Mag and +Heal, Derive (almost?) entirely from Sorcery stat
* Merge magic and poison resistance (Not sure about.  In my mind, poison is simply one of the "magical" elements)
* Distinguish +Sorcery from +Piety.  As it is, they both grant +MP, +Heal, and +MRes.  They feel like very similar stats.  What about making +Sorc the offensive magical stat, and +Piety the defensive magical trait?

Devin: I'm going to revamp parts of this, partly because of your good ideas!

+Mag and +Heal should be the same.  Sorcery should apply for wizard types and Piety performs the same role for clerical types.

Sorcery and piety need to be distinguished and I'll figure that out shortly.  Magic resistance is a stat that is compared primarily against status inducing spells and doesn't behave like a % elemental reduction.  That comment does make me feel the need to revisit a few poison skills now though.

I disagree about ranged and melee accuracy.  I don't think it is terribly complex as it is.  1/2 from strength 1/2 from dex.  We can discuss that further after I make some of the more agreed upon changes though.