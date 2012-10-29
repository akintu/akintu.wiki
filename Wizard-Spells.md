# Overview
Spells are associated with a school of magic.  Different classes have access to different portions of the total magical options based upon which school of magic as spell belongs to.  Wizard primary classes have access to all spells but may (via passive abilities) choose to specialize in some of them.

Spells have a minimum level at which point they become available for selection.  

## Casting spells
Spells cost AP and mana in combat.  Typically, multiple spells may be cast a turn and would function much like standard abilities with an added mana cost.  However, there are a few exceptions to this:

### Long charging spells.
  - These spells must begin on an earlier turn and will finish after a set number of turns.
  - You may still cast other spells while that long charge spell is building up with the remainder of your AP each turn.  
  - Your long charge spell is capable of being disrupted by incoming damage and certain abilities during that time, however.

### Preserved Spells
  - These spells will last indefinitely but will reduce your maximum AP for each turn it is active.  
  - These are typically powerful buffing spells but they may also be powerful AoE DoT attacks that leave you personally vulnerable but if left unchecked will destroy all foes quickly.


# List of Spells
To be completed...

# Discussion

2. What method of learning spells should we implement?  Options Devin has thought of:
	- Learn via levelup: Spells are either chosen or preset and are given during certain level-ups.
	- Learn via spellbook: Most spells are found in the dungeon and are memorized via spellbook, exhausting the spellbook.
	- Wands only: Most (all?) spells are performed via magic wand and no inherent spells are bestowed upon the character.

Kyle: I hate the wands only idea.  When my character gains an ability that makes the game fun, I don’t want to face losing the source of that fun when I run out of charges.  I want the game to progress, adding to the options for my fun rather than me having to give up things that I liked.  As for levelup or spellbook, random consumable spellbooks may never give the player a spell he likes, and discourage him from playing further.  Allowing the player some choice in what he gets first facilitates fun, and gets him invested in his character.  Not that spellbook mechanic couldn’t be tweaked to support these ideals, but I think levelup best lends itself to what I think would work best.

Josh: I have to agree about the permanent learning.

Devin: I agree with levelup spells overall.  However, it might be neat to have a small number of spells only found in spellbooks.  However, that would involve implementing spellbook learning for only a rare chance of finding spells that way... it might not be worth the time invested coding.

Colton: Definitely should be mostly player-chosen on leveling up, and permanent.  I’ve never cared much for spellbooks, but am not against them either, but they should be utility spells, not the main spells.

