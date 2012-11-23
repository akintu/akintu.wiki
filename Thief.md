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
  - Effect: Melee Attack; Attack from stealth from directly behind, or on either rear diagonal.  If using a knife-type weapon you have +50% critical chance, +100% critical magnitude, and +5 accuracy (unless dual wielding.)  If using a sword-type weapon (one handed), +25% critical chance, +50% critical magnitude, and +9 accuracy (unless dual wielding.)  No other weapons can perform a backstab.  Breaks stealth.
  - Cooldown: 1 Turn

- **Lockpicking** (Out of Combat)
  - Effect: Attempt to unlock a locked door or treasure chest without a key.  Chance of success is dependent on [[Cunning]].

- **Swipe Potion** (Active)
  - Flavor Text: *Steal from the rich and give to the... thirsty.*
  - Cost: 3 AP
  - Effect: Theft; If the target is carrying a potion of any kind, attempt to steal it and add it to your inventory.  Typically only works on humanoids.  Does not immediately consume potion.  Chance of success = (Player Cunning - Target Cunning) * 9%.
  - Range: Melee
  - Cooldown: 1 Turn

## Skills

### Level 2

- **Disarm Trap**
  - Cost: 17 AP
  - Effect: Utility; Success is dependent on Cunning and [[Trap Rating]].  Must be able to detect trap.  May be used out of combat.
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
  - Cost: 5 AP
  - Effect: Melee Debuff; Lowers enemy dodge rating by 10. Success chance = Your cunning - Their cunning * 8% (Max 72%); mindless enemies are immune.
  - Duration: 2 Turns (does not stack)
  - Flavor Text: *Some of the time they fall for it every time.*

- **Tunnel Vision**
  - Cost: 8 AP
  - Effect: Self-Buff; Select an enemy.  +5 Ranged Accuracy against that enemy, +7 Dodge vs. Ranged attacks from that enemy.  -2 Dodge overall.  (Note: +7 - 2 = +5 Dodge vs. ranged from target.)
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
  - Rank I: +1 Dodge, +1 Accuracy, +2% Critical chance
  - Rank II: +2 Dodge, +2 Accuracy, +4% Critical chance
  - Rank III: +3 Dodge, +3 Accuracy, +6% Critical chance
  - Rank IV: +5 Dodge, +5 Accuracy, +8% Critical chance

- **Two-weapon Fighting**: Bonus to critical magnitude if wielding two weapons at once.
  - Rank I: +5% Critical magnitude
  - Rank II: +8% Critical magnitude
  - Rank III: +10% Critical magnitude
  - Rank IV: +13% Critical magnitude

- **Clever**: Bonus magic resistance vs. all spells.
  - Rank I: +2 Magic resist.
  - Rank II: +4 Magic resist.
  - Rank III: +6 Magic resist.
  - Rank IV: +8 Magic resist.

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

### Level 3 Unlocked

- **Clever**: Bonus magic resistance vs. mental spells and a smaller amount against all spells.
  - Rank I: +2 Magic resist vs. mental spells, +1 additional magic resist against all spells.
  - Rank II: +4 Magic resist vs. mental spells, +1 additional magic resist against all spells.
  - Rank III: +6 Magic resist vs. mental spells, +2 additional magic resist against all spells.
  - Rank IV: +8 Magic resist vs. mental spells, +2 additional magic resist against all spells.
  - Rank V: +10 Magic resist vs. mental spells, +3 additional magic resist against all spells.

- **Lucky**: Increases trap avoidance and a tiny bit of critical hit chance.
  - Rank I: +5 Trap Avoid, +0.5% critical hit chance
  - Rank II: +7 Trap Avoid, +1% critical hit chance
  - Rank III: +9 Trap Avoid, +1.5% critical hit chance
  - Rank IV: +12 Trap Avoid, +2% critical hit chance


- **Discerning Eyes**: Increased Awareness and effective Cunning vs. disarming Traps.
  - Rank I: +5 Awareness, +1 Effective Cunning
  - Rank II: +7 Awareness, +2 Effective Cunning
  - Rank I: +9 Awareness, +3 Effective Cunning
  - Rank I: +11 Awareness, +4 Effective Cunning

# This is old; but do not delete

## Starting skills:

- Movement: 3 AP
- Base Attack: 5 AP ::: 
- Quick Strike: 3 AP ::: (Attack Accuracy -12, Strength bonus damage - 50%)
- Stealth: 11 AP ::: (Monsters stop attacking rogue if other players are unstealthed, if no other unstealthed targets are available such as in single-player, monsters have a 25% chance to miss the rogue due to stealth, some monsters are unaffected, allows for stealth based skills, movement cost becomes 5AP instead of 3AP, attacks break stealth unless otherwise specified.)

## Level 2 unlocked options: (Choose One)

### Active Abilities:
- Backstab: 10 AP ::: Requires stealth, breaks stealth, attack accuracy +10, critical hit chance +50% (additive), critical hit bonus damage + 50%, 5% chance + 1% per 20 cunning (max 10% total) of stunning foe for 1 turn (unless immune to stun.)
- Apply Basic Poison: 1 AP ::: Uses 1x *basic poison*, attacks for rest of the battle deal 20% base weapon damage as poison damage.  Removed if another poison is applied.  Poison rating of 10 + Cunning/4 (for purposes of poison resist.) 
- Feint: 5 AP, ( If successful, lower enemy dodge rating by 15 for two turns; success chance dependent on Cunning score; some enemies may be immune; does not stack. )  Must be adjacent to enemy.

### Passive Abilities:
- Evasive I: +5 Dodge rating
- Stealthy Daggers I: +1 Accuracy with daggers, +2 if attacking from stealth with daggers.
- Dueling I: Reserved for one-handed fighting style
- Two-weapon Fighting I: Reserved for two-handed fighting style

## Level 3 unlocked options: (Choose One)

### Active Abilities: 
- Disarm Trap: 17 AP ::: Success depends on the complexity of trap vs. Cunning attribute.  Must be adjacent to trap and able to detect trap.  May be used out of combat.
- Hit and Run: 5 AP [1x/turn Cooldown] ::: Basic melee attack followed by moving two spaces away from the target (if possible)

### Passive Abilities:
- Clever I: +4 Magic resist vs. mental spells, +1 additional magic resist against all spells.
- Lucky I: +5 Trap Avoid rating, +0.5% critical resistance

### Improved Abilities:
- Improved Stealth: AP cost reduced by one.  Affected monster miss rate vs. rogue increased by 3%. (totals = 10 AP, 28% chance to miss.)

### Improved Passives:
- Evasive II: +10 Dodge Rating

## Level 4 Options (Choose two)

### Active Abilities:
- Apply Crippling Poison: 1 AP ::: Uses 1x *crippling poison*, attacks for the rest of the battle have a 75% chance of lowering enemy dodge rating by 5, melee and ranged attack accuracy by 3, critical resistance by 2%, and have a 2% chance to fail when casting a spell.  Effect does not stack and lasts four turns. Posion rating of 12 + Cunning/4.  Removed if another poison is applied.
- Agile Position: 5 AP ~ends turn~ ::: +15 Dodge rating for 1 turn.
	
### Passive Abilities:
- Minimize I: +10 Dodge Rating vs. ranged attacks
- Discerning Eyes I: +5 Trap Awareness, +1 Effective Cunning vs. disarming traps

### Improved Abilities:
- Improved Feint: Reduces enemy dodge rating by an additional 3 points. (total = 18)

### Improved Passives:
- Stealthy Daggers II: +1 Accuracy with daggers, +2 if attacking from stealth with daggers, +1 damage with daggers. (totals = +2 accuracy or +4 if attacking from stealth, +1 damage.)
- Lucky II: +5 more trap avoid rating, +0.5% more critical resistance (total = +10 trap avoid, +1% crit resist.)