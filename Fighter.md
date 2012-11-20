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

- Starting HP: Base 50 + 4 * 6 Constitution + 40 Fighter Bonus = 114 HP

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

- **Mighty Blow** (Active)
  - Cost: 9 AP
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
  - Cost: 3 AP
  - Effect: Melee Attack; Attack Accuracy -10, Force * 0.50
  - Flavor Text: *Keep swinging! One of them has got to hit, right?*

- **Precise Blow**
  - Cost: 7 AP 
  - Effect: Melee Attack; Attack Accuracy + 4
  - Flavor Text: *Some fighters rely on more than brute strength.  They're the ones that actually hit their targets.*

### Level 4

- **Thrust**
  - Cost: 5 AP
  - Effect: Melee Attack; Must have a sword equipped.  Deal piercing damage instead of slashing.
  - Cooldown: 1x per turn
  - Flavor Text: *Sometimes hack-n-slash isn't enough.*

- **Clobber**
  - Cost: 10 AP
  - Effect: Melee Attack; Must have a club equipped.  Accuracy - 3, +5% Armor penetration, 20% Chance to stun against some enemies.  Large and Huge monsters are immune.
  - Flavor Text: *Excessive impact to the head has never been recommended by the medical community.*

### Level 6

- **Wound Leg**
  - Cost: 9 AP
  - Effect: Melee Debuff; Deals no damage, Attack Accuracy -10, if successful, decreases enemy dodge rating by 25 and may decrease movement speed by 50%.  Effective vs. creatures with legs.
  - Duration: 3 Turns
  - Flavor Text: *It is surprisingly difficult to run with a broken leg.*

- **Wound Arm**
  - Cost: 9 AP 
  - Effect: Melee Debuff; Deals no damage, Attack Accuracy -10, if successful, decreases enemy accuracy by 10 and enemy attack power by 10%.  Effective vs. creatures with arms.
  - Duration: 3 Turns
  - Flavor Text: *He said it was just a flesh wound.*

## Traits

- **Parry**
  - If facing a melee attacker (front or diagonal), Gain bonus Dodge vs. attacker
  - Rank I: +2 Dodge
  - Rank II: +4 Dodge
  - Rank III: +6 Dodge
  - Rank IV: +11 Dodge

- **Preparation**
  - If no attacks were attempted the previous turn, Gain bonus accuracy on your next attack.
  - Rank I: +8 Accuracy
  - Rank II: +11 Accuracy
  - Rank III: +14 Accuracy
  - Rank IV: +18 Accuracy

- **Tank**
  - If wearing heavy armor, gain bonus damage resistance.
  - Rank I: +1% DR
  - Rank II: +2% DR
  - Rank III: +4% DR
  - Rank IV: +7% DR

- **Fencer**
  - If NOT wearing heavy armor, Gain bonus Melee Attack Accuracy
  - Rank I: +2 Melee Accuracy
  - Rank II: +4 Melee Accuracy
  - Rank III: +6 Melee Accuracy
  - Rank IV: +9 Melee Accuracy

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
  - Rank I: +15 lbs, +1% Fire Resistance, +1% Cold Resistance
  - Rank II: +30 lbs, +2% Fire Resistance, +2% Cold Resistance
  - Rank III: +45 lbs, +3% Fire Resistance, +3% Cold Resistance
  - Rank IV: +70 lbs, +5% Fire Resistance, +5% Cold Resistance

- **Hammer and Anvil**
  - Deal additional overall damage with melee attacks against an enemy with its back against a wall (or similar immovable surface.)
  - Rank I: +5% Overall damage
  - Rank II: +10% Overall damage
  - Rank III: +15% Overall damage
  - Rank IV: +20% Overall damage


# This section downward is old and unrelated to our new class system.
Please do not delete it as I need to draw ideas from it for the new class system.

## Level 4 Options: (Choose one)

### Active Abilities:
- Rush: 7 AP/8 AP with heavy armor [Cooldown 2 Turns] (Move.  If your movement lands next to an enemy and you are directly facing that enemy, Attack.  That attack deals +20% damage overall.  If you are wearing heavy armor, the attack also deals additional bludgeoning damage equal to 40% of your armor’s DR.
- True Friend: 10 AP ~Ends Turn~ (If you end your turn next to another player that is not a Fighter or a Barbarian, you will receive all melee attacks directed at that player with a 90% certainty.  Includes the benefits of Brace including any improvements to Brace learned.)
 
### Passive Abilities:
- Stoic I: If a physical enemy attack would deal less than 10% of your maximum health, there is a 50% chance you will ignore the damage altogether.

## Level 5 Options: (Choose one)

### Active Abilities:
- Brave Strike: 10 AP [1x/turn cooldown], ( -10 Accuracy, +30% critical chance: additive )
- Combo Attack: 6 AP, ( -2 Accuracy; +10% Damage +1 Accuracy +1% critical chance and +3% additional critical damage per combo attack preceding current combo attack in this turn.)
- Feint: 5 AP, ( If successful, lower enemy dodge rating by 15 for two turns; success chance dependent on Cunning score; some enemies may be immune; does not stack. )
