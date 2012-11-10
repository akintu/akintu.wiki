# Overview
Spells are associated with a school of magic.  Different classes have access to different portions of the total magical options based upon which school of magic as spell belongs to.  Wizard primary classes have access to fewer spells than specialists but will have more mana, and more spellpower with which to cast them.

Spells have a minimum level at which point they become available for selection.  

## Casting spells
Spells cost AP and mana in combat.  Typically, multiple spells may be cast a turn and would function much like standard abilities with an added mana cost.  However, there is an exception to this:

### Preserved Spells
  - These spells will last indefinitely but will reduce your maximum AP for each turn it is active.  
  - These are typically powerful buffing spells but they may also be powerful AoE DoT attacks that leave you personally vulnerable but if left unchecked will destroy all foes quickly.

## Spellpower vs. Magic Resistance

Upon casting an offensive spell, your spellpower is compared against the target's magic resistance. 

Usually, the only thing that matters is that your spellpower is not 1/3 or less than the rolled magic resistance.  However, some spells will be more sensitive to magic resistance, for better or for worse.

The details are listed in [[Magical Resistance & Spellpower]].

## Schools of Magic

The schools of magic (and who can use them) are as follows:

- Enchantment (Spellsword only)
  - Known for powerful buffing spells.

- Bane (Nightblade only)
  - Includes debuffs, shadow and poison damage spells.

- Mental (Tactician only)
  - Known for crowd control abilities.

- Mystical (Anyone)
  - Known for magic dealing arcane damage and self-buffs.

- Illusion (Anyone)
  - Known for clever obfuscation and confusing foes.

- Primal (Anyone)
  - Known for magical attacks dealing fire, cold, and electric damage.

- Natural (Anyone)
  - Known primarily for healing arts but includes some high power divine damage spells as well as some poison spells.

# List of Spells

## [[Level 1 Spells]] (Available at Start)

- **Arcane Dart** (Mystical)
- **Arcane Warding** (Mystical)
- **Mystic Shield** (Mystical)
- **Flicker of Life** (Natural)
- **Singe** (Primal)
- **Chill** (Primal)
- **Suggest: Laziness** (Mental)
- **Cloud Vision** (Bane)
- **Zone of Silence** (Illusion)
- **Blurry** (Illusion)
- **Lesser Weapon Enhance** (Enchantment)
- **Lesser Flaming Weapon** (Enchantment)

## [[Level 2 Spells]]

- **Arcane Cross** (Mystic)
- **Hovering Shield** (Mystic)
- **Haunt** (Bane)
- **Fright** (Bane)
- **Stone Guard** (Natural)
- **Infection** (Natural)
- **Shock** (Primal)
- **Temperature Control** (Primal)
- **Stutter** (Mental)
- **Suggest: Cowardice** (Mental)
- **Pit** (Illusion)
- **Smoke Screen** (Illusion)
- **Shrink** (Enchantment)
- **Lesser Frost Weapon** (Enchantment)

## [[Level 3 Spells]]

- **Burst** (Mystic)
- **Lesser Identification** (Mystic)
- **Runic Circle of Protection** (Mystic)
- **Decrepit Touch** (Bane)
- **Candle of Life** (Natural)
- **Expunge** (Natural)
- **Torrent** (Primal)
- **Lightning Bolt** (Primal)
- **Fever** (Mental)
- **Periphery** (Illusion)
- **Lesser Spellhunger Weapon** (Enchantment)

## [[Level 4 Spells]]

- **Runic Circle of Defiance** (Mystic)
- **Arcane Missile Barrage** (Mystic)
- **Shock Infusion** (Primal)
- **Icy Mist** (Primal)
- **Exude Darkness** (Bane)
- **Light of the Living** (Natural)
- **Spiritual Beam** (Natural)
- **Dump Mana** (Mental)
- **Dazzling Lights** (Illusion)

# Discussion

2. What method of learning spells should we implement?  Options Devin has thought of:
	- Learn via levelup: Spells are either chosen or preset and are given during certain level-ups.
	- Learn via spellbook: Most spells are found in the dungeon and are memorized via spellbook, exhausting the spellbook.
	- Wands only: Most (all?) spells are performed via magic wand and no inherent spells are bestowed upon the character.

Kyle: I hate the wands only idea.  When my character gains an ability that makes the game fun, I don’t want to face losing the source of that fun when I run out of charges.  I want the game to progress, adding to the options for my fun rather than me having to give up things that I liked.  As for levelup or spellbook, random consumable spellbooks may never give the player a spell he likes, and discourage him from playing further.  Allowing the player some choice in what he gets first facilitates fun, and gets him invested in his character.  Not that spellbook mechanic couldn’t be tweaked to support these ideals, but I think levelup best lends itself to what I think would work best.

Josh: I have to agree about the permanent learning.

Devin: I agree with levelup spells overall.  However, it might be neat to have a small number of spells only found in spellbooks.  However, that would involve implementing spellbook learning for only a rare chance of finding spells that way... it might not be worth the time invested coding.

Colton: Definitely should be mostly player-chosen on leveling up, and permanent.  I’ve never cared much for spellbooks, but am not against them either, but they should be utility spells, not the main spells.