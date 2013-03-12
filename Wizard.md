# Role

The wizard base class is a component in the following classes:

[[Battle Mage]], [[Trickster]], [[Arcane Archer]], [[Sorcerer]], [[Nightblade]], [[Spellsword]], and [[Tactician]].

# Statistics

## Starting Statistics
All starting statistics are modified by which race and secondary class is chosen.  However here are the unadjusted stats for the Wizard:

- Strength: 5
- Dexterity: 10
- Cunning: 7
- Sorcery: 19
- Piety: 14
- Constitution: 7

- Starting HP: Base 50 - 4 * 3 Constitution + 0 Wizard Bonus = 38 HP
- Starting MP(Primary): Base 50 + 4 * 4 Piety = 66 MP

## Starting as a secondary
Characters with Wizard as a secondary class gain the following bonuses:

- +4 Sorcery
- +2 Piety
- Starting MP Base = 30

## Levelup Stats

Fractions of a point are applied only once they total whole numbers.

- Strength: +0
- Dexterity: +1/4
- Cunning: +0
- Sorcery: +3/2
- Piety: +1
- Constitution: +1/4

- HP Gained: Base 5 + 0 Wizard Bonus = 5 HP (not including Constitution bonuses)
- MP Gained (primary): 10 MP (not including Piety bonuses)
- MP Gained (secondary): 5 MP (not including Piety bonuses)

# Wizard Spell Learning

All classes capable of casting spells may choose any spells from the Mystical, Primal, Natural, and Illusion schools of magic. Each Wizard-secondary class has access to an exclusive school of magic.  However, as they are not primarily Wizards, they will have less mana and spellpower to use them with.

Wizard Primaries are given three spells on character creation and select one spell every even level and two every odd level afterward.  However, Wizard-primaries only select skills every 4th level.

Wizard Secondaries have a single spell chosen for them on character creation and select one spell each level afterward.  Wizard-secondaries only select active abilities every 3rd level.

Spells are chosen from tiers of magic.  Each tier spans across four levels.  The first tier is for levels 1-4, the second from 5-8, etc.  Characters cannot choose spells from tiers outside their level range.

# Abilities

## Starting Abilities

- **Magic Guard**
  - Cost: 3 AP, ~Ends Turn~
  - Effect: Self-buff; Prepare for incoming magic attacks.  +3 Magic resist, +10% Arcane Resistance.  Will not break stealth.
  - Duration: Next turn only

## Skills

### Level 2

- **Gather**
  - Cost: 7 AP
  - Effect: Self-buff; Gather magical energy in the environment.  +5 Spellpower
  - Duration: Remainder of this turn

- **Reverse Hex**
  - Cost: 10 AP
  - Effect: Dispel; Remove one random negative status effect from an ally or yourself.
  - Cooldown: 4 Turns (5 turns in program code.)
  - Range: 1 tile (melee)

### Level 4

- **Spell Sight**
  - Cost: 3 AP
  - Effect: Self-buff; +3 Spellpower, +5 Ranged Accuracy, lasts until your next spell or ranged attack used.
  - Cooldown: 1 Turn

### Level 6

- **Runic Dust**
  - Cost: 5 AP
  - Effect: Debuff; Throw ancient dust on a foe, lowering its magic resistance by 2 + 1 per level.
  - Range: Melee
  - Duration: 3 Turns (does not stack)
  - Cooldown: 1x per turn

### Level 8

- **Befuddle**
  - Cost: 12 AP
  - Effect: Debuff/Tactical; Pose a confusing paradox to your foe.  Decreases the chance the enemy will target you and will **Rarely** cause a one turn stun.
  - Range: 3 Tiles
  - Cooldown: 3 Turns

## Traits

- **Reservoir**:
  - Gain a permanent bonus to your maximum mana.
  - Rank I: +10 Max mana
  - Rank II: +15 Max mana
  - Rank III: +20 Max mana
  - Rank IV: +25 Max mana

- **Survivor**: 
  - Gain a permanent bonus to your maximum health.
  - Rank I: +4 Max HP
  - Rank II: +8 Max HP
  - Rank III: +12 Max HP
  - Rank IV: +16 Max HP

- **Spell Focus: Illusion**:
  - Give various benefits to casting Illusion spells. (Benefits only apply to illusion spells.)
  - Rank I: Illusion spells Refund 1 MP, +1 Spellpower.
  - Rank II: Illusion spells Refund 1 MP, +2 Spellpower, +1 Magic Resist vs. illusion
  - Rank III: Illusion spells Refund 2 MP, +3 Spellpower, +2 Magic Resist vs. illusion
  - Rank IV: Illusion spells Refund 2 MP, +5 Spellpower, +4 Magic Resist vs. illusion

- **Spell Focus: Primal**:
  - Give various benefits to casting Primal Spells (Benefits other than max MP only apply to primal spells.)
  - Rank I: +2 Spellpower, +1 Maximum MP
  - Rank II: +4 Spellpower, +2 Maximum MP, +1 Magic resist vs. primal
  - Rank III: +6 Spellpower, +3 Maximum MP, +2 Magic resist vs. primal
  - Rank IV: +8 Spellpower, +5 Maximum MP, +4 Magic resist vs. primal

- **Spell Focus: Natural**:
  - Give various benefits to casting Natural Spells (Benefits only apply to Natural spells.)
  - Rank I: +1 Spellpower, +5% Healing
  - Rank II: +2 Spellpower, +10% Healing
  - Rank III: +3 Spellpower, +15% Healing
  - Rank IV: +4 Spellpower, +20% Healing

- **Spell Focus: Mystic**:
  - Gives various benefits to casting Mystic Spells (Benefits only apply to Mystic spells.)
  - Rank I: +2 Spellpower, +1 Magic resist vs. mystic
  - Rank II: +4 Spellpower, +2 Magic resist vs. mystic
  - Rank III: +6 Spellpower, +3 Magic resist vs. mystic
  - Rank IV: +8 Spellpower, +4 Magic resist vs. mystic

- **Spell Focus: Bane**:
  - Gives various benefits to casting Bane spells (benefits other than +elemental damage apply only to Bane spells.)
  - Rank I: +1 Spellpower, +7% Shadow Damage
  - Rank II: +2 Spellpower, +14% Shadow Damage
  - Rank III: +3 Spellpower, +21% Shadow Damage
  - Rank IV: +4 Spellpower, +28% Shadow Damage

- **Spell Focus: Enchantment**:
  - Gives various benefits to casting Enchantment spells (benefits apply only to Enchantment spells.)
  - Rank I: +1 Spellpower, Enchantment spells Refund 1 MP
  - Rank II: +2 Spellpower, Enchantment spells Refund 2 MP
  - Rank III: +4 Spellpower, Enchantment spells Refund 2 MP
  - Rank IV: +5 Spellpower, Enchantment spells Refund 3 MP

- **Spell Focus: Mental**:
  - Gives various benefits to casting Mental spells (benefits other than Max HP apply only to Mental spells.)
  - Rank I: +2 Spellpower, +2 HP
  - Rank II: +4 Spellpower, +4 HP
  - Rank III: +6 Spellpower, +6 HP
  - Rank IV: +8 Spellpower, +8 HP

# Below is old; but do not delete

### Level 12

- Meditate
  - Cost: 20 AP
  - Effect: Regen Mana; Recover 20% Maximum MP, +5 Spellpower, +5 Magic Resist
  - Duration: 1 Turn (spellpower and magic resist buff only.)
  - Cooldown: 2 Turns

### Level 16

- No native abilities gained

### Level 20 (Capstone)

- Doublecast: 
  - Cost: 1AP 
  - Effect: Offensive; Cast your next spell twice at no AP/Mana cost.  Level 15 spells and lower.
  - Cooldown: 1 Turn

- Counter Magic: 
  - Cost: 1AP
  - Effect: Self-buff; Next turn, reflect and ignore 40% of all damage from all spells.  DoT not affected.
  - Cooldown: 1 Turn

- Way of the Magi: {Passive} 
  - +20 Maximum Mana, +20 Magic Resist, +20% DR, Ranged physical attacks have a 30% chance of being ignored.

## Optional Active Abilities

### Level 2
- **Apply Salve**:
  - Cost: 7 AP
  - Effect: Healing; Apply a healing potion from your inventory onto an adjacent ally.
  - Cooldown: 1x per turn

## Optional Passive Abilities

### Level 2 Unlocked
- **Reservoir**:
  - Gain a permanent bonus to your maximum mana.
  - Rank I: +10 Max mana
  - Rank II: +15 Max mana
  - Rank III: +20 Max mana
  - Rank IV: +25 Max mana
  - Rank V: +40 Max mana

- **Survivor**: 
  - Gain a permanent bonus to your maximum health.
  - Rank I: +4 Max HP
  - Rank II: +8 Max HP
  - Rank III: +12 Max HP
  - Rank IV: +16 Max HP
  - Rank V: +24 Max HP

- **Digestion**:
  - Gain additional benefit from healing and mana potions.
  - Rank I: +10% Healing/Mana Potion Effect
  - Rank II: +15% Healing/Mana Potion Effect
  - Rank III: +20% Healing/Mana Potion Effect
  - Rank IV: +25% Healing/Mana Potion Effect
  - Rank V: +35% Healing/Mana Potion Effect

- **Sling Proficiency**: 
  - Gain additional accuracy when using slings and the attack may cost less AP.
  - Rank I: +3 Attack Accuracy with slings.
  - Rank II: +5 Attack Accuracy with slings.
  - Rank III: +7 Attack Accuracy with slings.
  - Rank IV: +10 Attack Accuracy with slings.
  - Rank V: Lowers AP cost of sling use to 4 AP (if not already at 4 or lower).



## Starting Abilities:

- Basic Attack: 9 AP
- Movement: 8 AP
- Meditate: 15 AP ( Recover 20% Mana )
- Focus: 2 AP ~Ends Turn~ ( Recover 1% Mana, Effective Sorcery next turn +5 )

## Level 4 Options: (Choose One)
### Passive Abilities:
- Reservoir I: +15 Maximum Mana
- Survivor I: +10 Maximum Hit Points
- Digestion I: +10% Healing/Mana Potion Effect
- Speed Walking I: Movement AP cost reduced by 1 (Total = 7AP)
- Sling Proficiency I: +3 Attack Accuracy, -2 AP cost of attacks with slings.

### Improved Abilities:
- Improved Meditation: +5% Mana recovered, - 1 AP cost (Totals= 14 AP, 25% Mana)
- Improved Focus: +1% Mana recovered, Sorcery +2 (Totals=2% Mana, +7 Sorcery)

## Level 8 Options: (Choose One)

### Passive Abilities:
- Walking Meditation I: Recover 2% Mana when moving.

### Improved Passive Abilities:
- Reservoir II: +30 Maximum Mana (total)
- Survivor II: +20 Maximum HP (total)
- Digestion II: +20% Healing/Mana Potion Effect (total)
- Sling Proficiency II: +3 more attack accuracy, -1 additional AP (total=+6 aa, 7AP)

### Improved Abilities:
- Grand Focus: +1% Mana recovered, Sorcery +2 (Totals=3% Mana, +9 Sorcery)
	
## Level 12 Options: (Choose One)
	
### Passive Abilities:
- Arcane Knowledge: Cannot fail to identify items, +10 Magic Resist Rating
- Sorcerer’s Flair: 5% Chance to regain 50% mana after finishing a spell that takes more than one turn to execute.
	
### Improved Passive Abilities: 
- Reservoir III: +45 Maximum Mana (total)
- Survivor III: +30 Maximum HP (total)
- Digestion III: +30% Healing/Mana Potion Effect (total)
- Sling Proficiency III: +3 Attack accuracy, -1 additional AP (total = +9 Accuracy, 6 AP)
- Speed Walking II: Movement AP cost reduced by 1 more (Total = 6 AP)
- Walking Meditation II: Recover 3% Mana when moving.

### Improved Abilities:
- Grand Meditation: +5% Mana recovered (Totals = 14 AP, 30% Mana)

## Level 16 Options: (Choose One)

### Improved Passive Abilities:
- Reservoir IV: +60 Maximum Mana (total)
- Survivor IV: +40 Maximum HP (total)
- Digestion IV: +40% Healing/Mana Potion Effect (total)
- Sling Proficiency IV: +3 Accuracy, -1 AP cost (Total = +12 Accuracy, 5 AP)
- Walking Meditation III: Recover 4% Mana when moving.

### Improved Abilities:
- Masterful Focus: +1% Mana recovered, Sorcery +5, +5 Magic Resist (Totals = 4% Mana recovery, +14 Sorcery, +5 Magic Resist Rating)
	
## Level 20 Options: (Choose One and One “Capstone” Ability)
	
### Improved Passive Abilities:
- Reservoir V: +80 Maximum Mana (total)
- Survivor V: +60 Maximum HP (total)
- Digestion V: +50% Healing/Mana Potion Effect (total), - 1 Potion AP cost
- Sling Proficiency V: +8 Accuracy, -2 AP cost (Total = +20 Accuracy, 3 AP)
- Walking Meditation IV: Recover 5% Mana when moving
- Speed Walking III: -1 AP cost when moving (Total = 5 AP)

### Improved Abilities:
- Masterful Meditation: +5% Mana recovered, -1 AP cost (Totals = 35% Mana, 13 AP)

### Capstone Abilities:
- Doublecast: 1AP, Cast the same spell twice at no AP/Mana cost.  (Some spells excluded.) [Cooldown 1 Turn]
- Counter Magic: 1AP, Next turn, reflect and ignore 40% of all damage from any magical
sources. [Cooldown 1 Turn]
- Way of the Magi: {Passive} +20 Maximum Mana, +20 Magic Resist, +20% DR, Ranged
physical attacks have a 30% chance of being ignored.