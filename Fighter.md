# Role

The fighter base class is a component in the following classes:

[[Barbarian]], [[Weapon Master]], [[Dragoon]], [[Spellsword]], [[Battle Mage]], [[Ninja]], and [[Anarchist]].

# Statistics

## Starting Statistics
All starting statistics are modified by which race and secondary class is chosen.  These are the base stats for the Fighter primary class.

- Strength: 16
- Dexterity: 12
- Cunning: 10
- Sorcery: 4
- Piety: 4
- Constitution: 16

- Starting HP: Base 50 + 4 * 6 Constitution + 35 Fighter Bonus = 109 HP

## Starting as a secondary

Characters with a Fighter secondary class gain the following:

- +3 Strength
- +3 Constitution

## Levelup Stats

Half of the bonus comes from your primary class, and half from your secondary class.
Fractions of a point are applied only once they total whole numbers.
Hit points are determined purely by your primary class.

- Strength: +1
- Dexterity: +2/3
- Cunning: +1/3
- Sorcery: +0
- Piety: +0
- Constitution: +1

- HP Gained: Base 5 + 3 Fighter Bonus = 8 HP (not including Constitution bonuses)

# Abilities

## Starting Abilities

- **Polearm Basics** (Passive) (No-icon)
  - Effect: Fighter-Primary classes suffer no accuracy penalties when using polearms.

- **Mighty Blow** (Active)
  - Cost: 8 AP
  - Effect: Melee Attack; Attack Accuracy - 5, Force modifier * 1.50
  - Flavor Text: *Hit a little harder, and hope they don't move.*

- **Brace** (Active)
  - Cost: 2 AP 
  - Effect: Defense; ~Ends turn~ DR + 5%
  - Flavor Text: *A true warrior knows how to take a hit.*

- **Dash** (Active)
  - Cost: 2 AP 
  - Cooldown: 3 Turns
  - Effect: Movement; Move as usual for only 2 AP.
  - Flavor Text: *Getting there is half the battle.*

## Skills

### Level 2

- **Quick Strike**
  - Cost: 4 AP
  - Effect: Melee Attack; Attack Accuracy -12, Force * 0.50.
  - Flavor Text: *Keep swinging! One of them has got to hit, right?*

- **Precise Blow**
  - Cost: 7 AP 
  - Effect: Melee Attack; Attack Accuracy + 5 and +3% Critical Hit Chance
  - Flavor Text: *Some fighters rely on more than brute strength.  They're the ones that actually hit their targets.*

### Level 4

- **Thrust**
  - Cost: 5 AP
  - Effect: Melee Attack; Must have a sword equipped.  Deal piercing damage instead of slashing and has +1 Accuracy.
  - Cooldown: 1x per turn
  - Flavor Text: *Sometimes hack-n-slash isn't enough.*

- **Clobber**
  - Cost: 8 AP
  - Effect: Melee Attack; Must have a club equipped.  Accuracy - 3, +10% Armor penetration, +10% Overall Damage, 25% Chance to stun.  Large and Huge monsters are immune.
  - Flavor Text: *Excessive impact to the head has never been recommended by the medical community.*

### Level 6

- **Wound Leg**
  - Cost: 9 AP
  - Effect: Melee Debuff; Deals no damage, Attack Accuracy -10, if successful, decreases enemy dodge rating by 15 and has an Occasional chance to decrease movement speed by 2 tiles/move.
  - Duration: 3 Turns
  - Flavor Text: *It is surprisingly difficult to run with a broken leg.*

- **Wound Arm**
  - Cost: 9 AP 
  - Effect: Melee Debuff; Deals no damage, Attack Accuracy -10, if successful, decreases enemy accuracy by 7 and enemy attack power by 20%.
  - Duration: 3 Turns
  - Flavor Text: *He said it was just a flesh wound.*

### Level 8

- **Combo Attack**
  - Cost: 6 AP
  - Effect: Melee Attack; -2 Accuracy, +10% Damage and gains +2 Accuracy, +2% critical chance and +10% critical damage per combo attack preceding current combo attack in this turn.

- **Rush** 
  - Cost: 7 AP/8 AP with heavy armor
  - Effect: Move.  If your movement lands next to an enemy and you are directly facing that enemy, Attack.  That attack deals +20% damage overall.  If you are wearing heavy armor, the attack also deals additional bludgeoning damage equal to 40% of your armor’s DR.
  - Cooldown: 2 Turns

## Traits

- **Parry**
  - If facing a melee attacker (front or diagonal), Gain bonus Dodge vs. attacker
  - Rank I: +2 Dodge
  - Rank II: +4 Dodge
  - Rank III: +6 Dodge
  - Rank IV: +11 Dodge

- **Preparation**
  - If no physical attacks were attempted the previous turn, Gain bonus accuracy on your next attack.
  - Rank I: +8 Accuracy
  - Rank II: +11 Accuracy
  - Rank III: +14 Accuracy
  - Rank IV: +18 Accuracy

- **Tank**
  - If wearing heavy armor, gain bonus damage resistance.
  - Rank I: +3% DR
  - Rank II: +5% DR
  - Rank III: +7% DR
  - Rank IV: +10% DR

- **Fencer**
  - If NOT wearing heavy armor, Gain bonus Melee Attack Accuracy and Melee Dodge
  - Rank I: +2 Melee Accuracy, +1 Melee Dodge
  - Rank II: +4 Melee Accuracy, +1 Melee Dodge
  - Rank III: +6 Melee Accuracy, +2 Melee Dodge
  - Rank IV: +9 Melee Accuracy, +2 Melee Dodge

- **Shield Resilience**
  - While equipped with a shield, you are gain resistance to knockback and bonus dodge vs. ranged attacks.
  - Rank I: +30% Knockback resistance, +1 Dodge vs. ranged
  - Rank II: +60% Knockback resistance, +2 Dodge vs. ranged
  - Rank III: +90% Knockback resistance, +3 Dodge vs. ranged
  - Rank IV: Knockback immunity, +4 Dodge vs. ranged

- **Bully** 
  - While equipped with a two-handed weapon, all attacks against enemies of medium or small size gain additional force, Accuracy, and critical chance.
  - Rank I: Force * 1.05, +2 Accuracy, +0.5% Critical Chance
  - Rank II: Force * 1.10, +3 Accuracy, +1% Critical Chance
  - Rank III: Force * 1.15, +4 Accuracy, +1.5% Critical Chance
  - Rank IV: Force * 1.25, +5 Accuracy, +2% Critical Chance  

- **Boldness**
  - If attacking a large or huge enemy, your melee attacks strike with additional Force.
  - Rank I: Force * 1.15 vs. huge (1.05 vs. large)
  - Rank II: Force * 1.30 vs. huge (1.10 vs. large)
  - Rank III: Force * 1.45 vs. huge (1.15 vs. large)
  - Rank IV: Force * 1.60 vs. huge (1.20 vs. large)

- **Well-traveled**
  - Gain a bonus to fire and cold elemental resistance as well as carrying capacity.
  - Rank I: +15 lbs, +2% Fire Resistance, +2% Cold Resistance
  - Rank II: +30 lbs, +4% Fire Resistance, +4% Cold Resistance
  - Rank III: +45 lbs, +6% Fire Resistance, +6% Cold Resistance
  - Rank IV: +70 lbs, +9% Fire Resistance, +9% Cold Resistance

- **Hammer and Anvil**
  - Deal additional overall damage with melee attacks against an enemy with its back against a wall (or similar immovable surface.)
  - Rank I: +8% Overall damage
  - Rank II: +15% Overall damage
  - Rank III: +23% Overall damage
  - Rank IV: +30% Overall damage
