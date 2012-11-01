# Overview

Characters start with a set mana pool which is adjusted by their Piety score (offset from 10 piety.)  Each level gives additional mana as well as each earned or equipped point of Piety.  

Wizard primaries all start with a base mana pool of 60 MP and gain 10 mana per level (beyond level one.)  Wizard secondaries all start with a base mana pool of 30 MP and gain 5 mana per level (beyond level one.)  Both classes gain 4 mana per point of Piety beyond 10.  Piety beneath 10 is not penalized.

Wizards have the advantage of having abilities that allow them to regenerate mana.  The particular abilities that do such varies depending on the secondary class of the Wizard.  Wizard optional passives contain bonuses to the effects of mana potions, giving Wizard secondaries a chance to regenerate some mana, but not as easily or without price as the Wizard primaries can.

When mana is exhausted, the only effect is the inability to cast spells.

# Discussion

2. Mana Recovery: As we will be using a mana based system for spellcasters, the issue of mana regeneration becomes a question of interest.  Let us go with the assumption that the mana state is reset at the end of combat (whether that means full mana or empty...) These options aren’t really mutually exclusive, so let’s discuss which combinations we like.
	- A. Mana Recovery via AP: Spellcasters can opt to recover some mana for a large amount of AP in their turn (say 60% of their AP).  This makes managing that resource simple, and completely in the hands of the player.
	- B. Mana Recovery per turn: Spellcasters gain a set amount of mana each turn, possibly modified by equipment and passive skills.
	- C. Mana Recovery via potions: A finite resource of mana potions which may be discovered or purchased within the dungeon are used to recover mana.
	- D. Mana Recovery via “standard” attack: Magic users have some kind of default magical (ranged) attack that deals a small amount of damage but also regenerates mana for every successful hit.
	- E. Reverse Mana System: This is from the classic video game Tactics Ogre.  Spellcasters start battle with NO mana and gain mana each turn.  In Tactics Ogre, potions were often used to fill the mana gauge in early combat.
	
Devin: I personally like A & C, with the potions being less frequently used.  

Colton: I can get on board with this.  A & C are good.  (But I’d be down with other ideas, too)

1. What resource/management system should we use for caster classes?  Options Devin has thought of:
	- Mana: spells cost different amounts of mana, which may or may not replenish automatically.
	- # of casts: similar to Dungeons and Dragons, each spell has its own finite number of casts per “day”.
	- Cooldown only: each spell has its own cooldown counter that must be reloaded before used again.
	- Wands only: caster classes start with, and are more proficient with, wands which cast their spells for them and have finite charges.  They must discover new wands as they progress to continue casting spells.

Kyle: Roguelike tradition dictates mana cost only, no cooldown.  The main problem with this approach is downtime from waiting for it to regenerate, and annoyance in carrying around a half-ton of mana potions.  I don’t know about all the roguelikes, but in Moria at least, you can simply execute a “Rest until recovered” command to fast-forward until you’re completely recharged.  Obviously, this would have issues in a realtime environment.  Cooldown only is an intriguing approach, and Guild Wars 2 at least mostly follows this school of thought.  I like it, but the biggest drawback to that is that it does kind of incentivize just hitting every button every time it’s available.  My idea is to go straight mana.  Since we have such a clear distinction between in and out of combat (zooming) and the player would presumably either wait for regeneration or drink a pot if they were in the game, why not just cut out the middleman and reset all resources at the end of each fight automatically?  And I mean that question sincerely.  I’m by no means an experienced game designer, I just have an idea, and want to know if others can think of a reason that it doesn’t make sense.  

Colton: I like this idea.  I *hated* having to eat and drink in WoW, much preferred the quick recharge on GW1.  

Devin: I think I will move this (and other questions) that seem settled to a “Settled Questions” section.  I preferred the mana system as well.  I think some spells may need a cooldown as well as a mana and AP cost, but that shouldn’t be the primary limiting factor.