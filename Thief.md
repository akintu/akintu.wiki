# Role

The thief base class is a component in the following classes:

[[Ninja]], [[Shadow]], [[Assassin]], [[Nightblade]], [[Trickster]], [[Weapon Master]], and [[Druid]].

# Statistics

## Starting Statistics
All starting statistics are modified by which race and secondary class is chosen.  However here are the unadjusted stats for the Thief:

- Strength: 10
- Dexterity: 16
- Cunning: 16
- Sorcery: 5
- Piety: 7
- Constitution: 8

- Starting HP: Base 50 - 4 * 2 Constitution + 20 Thief Bonus = 62 HP

## Starting as a secondary
Characters with a Thief secondary class start with the following bonuses:

- +3 Cunning
- +3 Dexterity

## Levelup Stats

Fractions of a point are applied only once they total whole numbers.  Levelup stats are determined by the sum of your primary and secondary classes' levelup stats.

- Strength: +1/3
- Dexterity: +1
- Cunning: +1
- Sorcery: +0
- Piety: +1/3
- Constitution: +1/3

- HP Gained: Base 5 + 1 Thief Bonus = 6 HP (not including Constitution bonuses)

# Abilities

## Starting Abilities

- **Stealth** (Active -- Thief Primary Only) 
  - Flavor Text: *From the master jewel thief to the common burglar, all thieves know how to avoid being seen.*
  - Cost: 7 AP
  - Effect: Avoid detection by enemies on the world map and in combat.  Attacking from in stealth will bring you out of stealth.  Movement cost is raised to 6 AP while in Stealth.  Particularly aware enemies may detect you despite your stealth.  If an enemy can detect you and attacks you physically, they have a 15% chance to miss you outright.  However, you gain no similar defensive bonus against spells.  Replaced by "Shadow Stealth" and "Conceal".  (See: [[Stealth Mechanics]])
  - Cooldown: 2 Turns

- **Backstab** (Active -- Thief Primary Only)
  - Flavor Text: *Facestabs never were quite as effective.*
  - Cost: 10 AP
  - Effect: Melee Attack; Attack from stealth from directly behind, or on either rear diagonal.  If using a knife-type weapon you have +50% critical chance, +100% critical magnitude, and +5 accuracy (unless dual wielding.)  If using a sword-type weapon (one handed), +33% critical chance, +65% critical magnitude, and +9 accuracy (unless dual wielding.)  No other weapons can perform a backstab.  If the attack is not critical it still gains +50% overall damage (+25% if dual-wielding). Breaks stealth.
  - Cooldown: 1 Turn

- **Lockpicking** (Out of Combat -- Thief primary only)
  - Effect: Attempt to unlock a locked door or treasure chest without a key.  Success is dependent on [[Cunning]].  If you fail to unlock a chest, you do not have the necessary Cunning to do so.  Repeat attempts will not change that outcome (unlike Bashing).

- **Chain Grasp**
  - Cost: 6AP
  - Effect: Debuff; Throw a chain to wrap around and otherwise distract your foe. If successful, will slow movement speed by 1 tile, give a 15% chance to fail casting spells, and lower dodge by 5. Huge enemies are immune. Chance of success = (Player Cunning - Target Cunning) * 9%, maximum = 90%.
  - Cooldown: 6 Turns (7 turns in program code)
  - Range: 6 tiles
  - Duration: 3 Turns

## Skills

### Level 2

- **Disarm Traps**
  - Cost: 6 AP
  - Effect: Utility; Disarm all adjacent, revealed traps. Success is dependent on Cunning and [[Trap Rating]].
  - Cooldown: 1x/Turn
  - Flavor Text: *Cut the red wire...wait, no! The green wire!*

- **Hit and Run**
  - Cost: 5 AP 
  - Effect: Melee Attack; Basic melee attack followed by moving two spaces away from the target if possible.  Avoids immediate counterattacks.
  - Cooldown: 1 Turn
  - Flavor Text: *Better not to be in swinging range when you make them angry.*

- **Agile Position**
  - Cost: 5 AP
  - Effect: Defensive; ~Ends Turn~ +12 Dodge.
  - Cooldown: 4 Turns
  - Duration : 1 Turn

### Level 4

- **Feint**
  - Cost: 4 AP
  - Effect: Melee Debuff; Lowers enemy dodge rating by 10. Success chance = Your cunning - Their cunning * 8% (Max 80%).
  - Duration: 2 Turns (does not stack)
  - Flavor Text: *Some of the time they fall for it every time.*

- **Far-Sighted Focus**
  - Cost: 8 AP
  - Effect: Self-Buff; +5 Ranged Accuracy, +7 Dodge vs. Ranged attacks.  -2 Dodge overall.  (Note: +7 - 2 = +5 Dodge vs. ranged.) Does not break stealth.
  - Duration: 3 Turns
  - Cooldown: 1x per turn

### Level 6

- **All or Nothing**
  - Cost: 6 AP
  - Effect: Melee/Ranged Attack; -22 Accuracy, +80% Critical Chance, +30% Overall Damage
  - Cooldown: 1 Turn

- **Redirect**
  - Cost: 10 AP
  - Effect: Tactical; Make a target enemy far less likely to attack you.
  - Cooldown: 2 Turns
  - Range: 5 Tiles

### Level 8

- **Dirty Shot**
  - Cost: 5 AP
  - Effect: Melee/Ranged Attack; Attack adds half of your cunning score to your [[might]] and has an **occasional** chance to stun the foe.  
  - Cooldown: 2 Turns

- **Shock Fator**
  - Cost: 11 AP
  - Effect: Debuff; Do something so shocking that the target cannot help but be stunned for a moment.  Has a **frequent** chance to stun the foe, a **reliable** chance to give a 15% attack power debuff, and a **reliable** chance to cause a 5% chance to fail to cast spells.  Mindless creatures are immune.
  - Range: 6 Tiles
  - Cooldown: 3 Turns
  - Duration (Attack power reduction/spell failure chance): 3 Turns   

## Traits

- **Uncanny Evasion** 
  - Increases dodge rating vs. ranged attacks.
  - Rank I: +3 Dodge
  - Rank II: +6 Dodge
  - Rank III: +9 Dodge
  - Rank IV: +12 Dodge

- **Stealthy Daggers** 
  - Grants bonus accuracy with knife weapons and even more if doing so from stealth, and a bonus to overall damage with knives.
  - Rank I: +1 Accuracy with knives, +2 from stealth, +2% Overall Damage.
  - Rank II: +2 Accuracy with knives, +4 from stealth, +3% Overall Damage.
  - Rank III: +3 Accuracy with knives, +6 from stealth, +4% Overall Damage.
  - Rank IV: +4 Accuracy with knives, +8 from stealth, +5% Overall Damage.

- **Dueling**: Bonus to dodge, accuracy, and critical chance if wielding one weapon and no shield.
  - Rank I: +2 Dodge, +2 Accuracy, +3% Critical chance
  - Rank II: +3 Dodge, +3 Accuracy, +6% Critical chance
  - Rank III: +4 Dodge, +4 Accuracy, +9% Critical chance
  - Rank IV: +6 Dodge, +6 Accuracy, +12% Critical chance

- **Two-weapon Fighting**: Bonus to critical magnitude if wielding two weapons at once.
  - Rank I: +5% Critical magnitude
  - Rank II: +8% Critical magnitude
  - Rank III: +10% Critical magnitude
  - Rank IV: +13% Critical magnitude

- **Clever**: Bonus magic resistance vs. all spells.
  - Rank I: +2 Magic resist, +1 Melee Dodge
  - Rank II: +4 Magic resist, +1 Melee Dodge
  - Rank III: +6 Magic resist, +2 Melee Dodge
  - Rank IV: +8 Magic resist, +2 Melee Dodge

- **Lucky**: Increases trap avoidance and a tiny bit of critical hit chance.
  - Rank I: +5 Trap Avoid, +0.5% critical hit chance
  - Rank II: +7 Trap Avoid, +1% critical hit chance
  - Rank III: +9 Trap Avoid, +1.5% critical hit chance
  - Rank IV: +11 Trap Avoid, +2% critical hit chance

- **Discerning Eyes**: Increased Awareness and effective Cunning vs. disarming Traps.
  - Rank I: +5 Awareness, +1 Effective Cunning
  - Rank II: +7 Awareness, +2 Effective Cunning
  - Rank III: +9 Awareness, +3 Effective Cunning
  - Rank IV: +11 Awareness, +4 Effective Cunning

- **Treasure Hunter**: Increased Gold Find
  - Rank I: +2% Gold Find
  - Rank II: +3% Gold Find
  - Rank III: +5% Gold Find
  - Rank IV: +8% Gold Find

- **Dilatant**: Increased HP, Carrying Capacity, Awareness, and Shadow Resistance
  - Rank I: +3 HP, +5 lbs, +1 Awareness, +1% SR
  - Rank II: +6 HP, +10 lbs, +2 Awareness, +2% SR
  - Rank III: +9 HP, +15 lbs, +3 Awareness, +3% SR
  - Rank IV: +14 HP, +25 lbs, +5 Awareness, +5% SR 
