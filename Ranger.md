# Role

The ranger base class is a component in the following classes:

[[Anarchist]], [[Druid]], [[Marksman]], [[Tactician]], [[Arcane Archer]], [[Dragoon]], and [[Assassin]].

# Statistics

## Starting Statistics
All starting statistics are modified by which race and secondary class is chosen.  However here are the unadjusted stats for the Ranger:

- Strength: 12
- Dexterity: 17
- Cunning: 12
- Sorcery: 4
- Piety: 7
- Constitution: 10

- Starting HP: Base 50 - 4 * 0 Constitution + 25 Ranger Bonus = 75 HP

## Starting as a secondary
Characters with Ranger as a secondary class start with the following bonuses:

- +3 Dexterity
- +2 Strength
- +1 Cunning

## Levelup Stats

Fractions of a point are applied only once they total whole numbers.  Levelup stats are determined by the sum of your levelup stats from your primary and secondary classes.  HP is only determined by your primary class.

- Strength: +1/3
- Dexterity: +1
- Cunning: +1/2
- Sorcery: +0
- Piety: +1/2
- Constitution: +2/3

- HP Gained: Base 5 + 2 Ranger Bonus = 7 HP (not including Constitution bonuses)

# Abilities

## Starting Abililties

- **Longbow Proficiency** (Passive)
  - Effect: Remove the penalty to accuracy when using longbows.
  - Flavor Text: *The longbow has long been a favorite weapon of Rangers everywhere.*

- **Expert Notch** (Active)
  - Cost: 7 AP
  - Effect: Ranged Attack; +6 Accuracy, must have short/longbow equipped.
  - Cooldown : 1x\turn
  - Flavor Text: *Practice makes perfect; or dead, in this case.*

- **Trap: Shrapnel** (Active -- Ranger Primary Only)
  - Cost: 5 AP
  - Effect: Tactical; Lay a trap down on your current tile that will deal 5-14 +7% per 5 cunning piercing damage to any enemy that steps on it.  (Trap Rating: 16 + 1 per 5 cunning)
  - Flavor Text: *Its amazing how much broken glass you can find laying around.  Especially when you bring a bag of it wherever you go.*
  - Cooldown: 1x per turn

## Skills

### Level 2

- **Tunnel Vision**
  - Cost: 10 AP
  - Effect: Self-buff; Increase your ranged accuracy by 10 and your Might by 3 but movement tiles drop by 1.
  - Duration: 4 Turns
  - Cooldown: 4 Turns
  - Flavor Text: *Sometimes you have to focus on what really matters in life.*

- **Trap: Sticky** (Ranger Primary Only)
  - Cost: 3 AP
  - Effect: Tactical; Lay down a trap that causes enemies to have their movement slowed by 1 tile per movement action. Trap rating = 24 + 1 per 6 cunning. Has two charges.
  - Duration (debuff): Three Turns
  - Cooldown: 1x per turn
  - Flavor Text: *It's so sticky I'm gonna die!*

- **Balm**
  - Cost: 5 AP
  - Effect: Self-Healing; Fashion a healing balm out of nearby components and immediately use it on yourself.  Recover 18% of maximum HP (+1% of max HP per 10 Cunning).
  - Cooldown: 2 Turn
  - Flavor Text: *The ranger is a firm believer in the ten second rule.*

- **Rapid Reload**
  - Cost: 3 AP
  - Effect: Ranged Attack; Attack Accuracy -8, Must have a crossbow equipped.
  - Flavor Text: *Miss me once, shame on you.  Miss me twice -- ARRGH, my eye!*

### Level 4

- **Ranger's Aim**
  - Cost: 2 AP
  - Effect: Self-Buff; +5 Accuracy and +1% critical hit chance for the remainder of this turn.
  - Cooldown: 1x/turn

- **Trap: Boulder-Pit** (Ranger Primary Only)
  - Cost: 5 AP
  - Effect: Tactical; Lay a trap down on your current tile that will deal 4-11 +10% per 5 cunning bludgeoning damage to any enemy that steps on it. Has a 30% Chance to stun small and medium enemies.  (Trap Rating: 30 + 1 per 6 cunning)
  - Cooldown: 1x per turn

### Level 6

- **Defensive Slash**
  - Cost: 10 AP 
  - Effect: Melee attack; Accuracy -3, Deals 75% overall damage but applies a self buff adding 10 to dodge rating if it hits.
  - Duration: 2 Turns (does not stack)

- **Double-Shot**
  - Cost: 7 AP
  - Effect: Ranged Attack; Fire two Ranged attacks against the same target.  Each has a 0% chance to critically hit but deals +5% overall damage.
  - Cooldown: 1x/turn

### Level 8

- **Trap: Tar** (Ranger Primary Only)
  - Cost: 5 AP
  - Effect: Tactical; Lay a trap down on your current tile that will cover the target in flammable tar that decreases fire resistance by 20% (or gives a 20% vulnerability) and weakens their physical attack power by 5%  (Trap Rating: 30 + 1 per 7 cunning)
  - Cooldown: 1x per turn
  - Duration (Debuff): 6 Turns (does not stack.)

## Traits

- **Wounding Projectiles**
  - Effect: All successful ranged attacks have a chance to lower enemy dodge rating for 2 turns.  Stacks up to 3 times.
  - Rank I: 10% chance, -5 Dodge
  - Rank II: 12% chance, -6 Dodge
  - Rank III: 15% chance, -7 Dodge
  - Rank IV: 18% chance, -8 Dodge

- **Melee Archery**
  - Effect: Reduces the miss rate from using a ranged weapon in melee range.
  - Rank I: -50% Penalty
  - Rank II: Penalty removed completely
  - Rank III: +4 Accuracy when using a ranged weapon in melee
  - Rank IV: +4 Accuracy, and +10% Overall Damage

- **Nature Training**
  - Effect: Increase poison tolerance and poison resistance.
  - Rank I: +2 Poison Tolerance, +2% Poison Resistance, +1 Poison Rating
  - Rank II: +3 Poison Tolerance, +4% Poison Resistance, +2 Poison Rating
  - Rank III: +4 Poison Tolerance, +6% Poison Resistance, +3 Poison Rating
  - Rank IV: +6 Poison Tolerance, +9% Poison Resistance, +5 Poison Rating

- **Explorer**
  - Effect: Increase Trap Evade, Awareness, and Gold Find
  - Rank I: +2 Trap Evade, +2 Awareness, +1% Gold Find
  - Rank II: +3 Trap Evade, +3 Awareness, +2% Gold Find
  - Rank III: +4 Trap Evade, +4 Awareness, +3% Gold Find
  - Rank IV: +5 Trap Evade, +5 Awareness, +4% Gold Find

- **Trapsmith**
  - Effect: Increase the Trap Rating of your traps
  - Rank I: +3 Trap Rating
  - Rank II: +6 Trap Rating
  - Rank III: +9 Trap Rating
  - Rank IV: +12 Trap Rating

- **Dangerous Traps**
  - Effect: Increase the overall damage of your damage dealing traps, but lowers the trap rating of all of your traps.
  - Rank I: +5% Overall Damage, -1 Trap Rating
  - Rank II: +10% Overall Damage, -2 Trap Rating
  - Rank III: +15% Overall Damage, -3 Trap Rating
  - Rank IV: +20% Overall Damage, -3 Trap Rating

- **Mastermind**
  - Effect: You gain confidence when starting a turn with at least four of your traps on the map, gaining magic resistance, knockback resistance, and critical hit chance.
  - Rank I: +2 Magic Resist, 10% Knockback Resist, +1% Critical Chance
  - Rank II: +4 Magic Resist, 20% Knockback Resist, +2% Critical Chance
  - Rank III: +6 Magic Resist, 30% Knockback Resist, +3% Critical Chance
  - Rank IV: +8 Magic Resist, 40% Knockback Resist, +4% Critical Chance

- **Follow-up Expert**
  - Effect: After successfully landing a melee attack, your ranged accuracy and ranged force increase for two turns.
  - Rank I: +2 Ranged Accuracy, Force * 1.15
  - Rank II: +4 Ranged Accuracy, Force * 1.25
  - Rank III: +6 Ranged Accuracy, Force * 1.35
  - Rank IV: +8 Ranged Accuracy, Force * 1.50

- **Trap Sadism**
  - Effect: If a monster triggers and is affected by one of your traps, you gain a bonus to critical magnitude for the next turn.
  - Rank I: +15% Critical Magnitude
  - Rank II: +30% Critical Magnitude
  - Rank III: +45% Critical Magnitude
  - Rank IV: +65% Critical Magnitude 