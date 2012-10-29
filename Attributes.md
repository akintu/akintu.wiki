# Overview
To be filled in

# List of Attributes

## Primary Statistics:

### Strength: 
- Increases physical damage with melee and ranged attacks (Excluding crossbows?)
- Moderately increases chance to hit with melee attacks.
- Allows the use of heavier armor

### Dexterity:
- Increases chance to hit with ranged attacks.
- Increases chance to evade attacks.
- Moderately increases chance to evade traps.
- Moderately increases chance to hit with melee attacks.

### Sorcery:
- Increases the power of all magical spells (if capable of casting spells.)
- Moderately increases available mana.
- Allows for the creation & identification of magical potions.
- Slightly increases magical resistance.
	
### Cunning:
- Increases the chance of landing critical hits.
- Increases the chance of detecting traps.
- Moderately increases the chance of evading traps.
- Decreases the chance of being critically hit by an enemy.
- Kyle: I'm sad there's no Charisma attribute, as that's a traditional stat for improving purchase and sale prices.  What about adding that in as a very small bonus to cunning?  Conceivably, the more cunning you are, the better you are at "fast-talking", even if the shopkeeper doesn't actually like you more.  

### Piety:
- Increases magic resistance.
- Increases the power of healing/defensive magic.
- Moderately increases available mana.

### Constitution:
- Increases health points.
- Increases resistance to poison.
- Slightly decreases the chance of being critically hit by an enemy.

## Derived Statistics:

### Health Points (HP): 
When you lose all HP, you die.  
- Increased by: Constitution (Heavily)

### Mana Points (MP): 
Used for casting spells.  
- Increased by: Sorcery (Moderately), Piety (Moderately)

### Melee Accuracy (mAcc): 
Rolled against enemy dodge rating to determine success on melee hits.
- Increased by: Strength (Moderately), Dexterity (Moderately)

### Ranged Accuracy (rAcc): 
Rolled against enemy dodge rating to determine success on ranged hits.
- Increased by: Dexterity (Heavily)

### Bonus Physical Damage (+Phys): 
Applied to most physical attacks with a modifier percent based on the weapon used and special ability used, if any.
- Increased by: Strength (Heavily)

### Bonus Magical Power (+Mag): 
Applied to spells dealing damage or other harmful effects with a modifier percent based on the spell chosen.
- Increased by: Sorcery (Heavily)

### Bonus Healing Power (+Heal): 
Applied to spells restoring health or granting defensive bonuses with a modifier percent based on the spell chosen.
- Increased by: Piety (Moderately), Sorcery (Moderately)

### Critical Hit Chance (Crit%): 
Used along with weapon type and enemy critical resistance to determine if an attack deals critical damage.  
- Increased by: Cunning (Heavily)
	
### Critical Hit Avoidance (CAvoid%): 
Used to reduce the chance of enemy critical hits being counted as such.  Crits avoided count as regular hits.
- Increased by: Cunning (Heavily), Constitution (Slightly)

### Magical Resistance (MRes): 
Used to resist the effects of some spells completely or to reduce damage from others.  Is compared against Magical Power to determine this.
- Increased by: Piety (Heavily), Sorcery (Slightly)

### Poison Resistance (PRes): 
Used to ignore the effects of a successful hit with a poisoned weapon (or spell?)
- Increased by: Constitution (Moderately)

### Dodge Rating (Dodge): 
Rolled against physical attacks to determine if they are avoided completely.
- Increased by: Dexterity (Heavily)

### Trap Evade (TEvade): 
Rolled against traps that are sprung to see if the effects can be dodged.
- Increased by: Dexterity (Moderately), Cunning (Moderately)

### Awareness (Aware): 
Used to determine if secret doors/treasure or traps can be seen on the real-time map.  Each secret door, secret treasure, or trap is rolled against once per player nearby.  If that roll is failed, the door/treasure cannot be found.  If it was a trap, it will only be discovered if it is sprung.
- Increased by: Cunning (Heavily)

### Damage Resistance (DR%): 
Used against physical attacks to shave off a percentage of the damage dealt.  Magical weapons may ignore some or all of this.  Has a hard limit at 80% and cannot be reduced below 0%.
- Increased only by armor or defensive spells (potions?)

### Ability Points (AP): 
Used to perform actions and movement.  
- Increased by certain uncommon items
- Is capped with at a bonus amount of +25% (20 -> 25)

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