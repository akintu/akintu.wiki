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

## Spellpower vs. Magic Resistance

Upon casting an offensive spell, your spellpower is compared against the target's magic resistance.  A roll from 75% to 100% of your spellpower is compared against a roll of 75% to 100% of their magic resistance.  The results are handled accordingly:

- Magic Resist is 3x or greater than Spellpower
  - Spell fails completely.
- Magic Resist is greater than Spellpower
  - Spell **may** have a reduced effect.
- Spellpower is between 1x and 2x the magic resistance
  - Spell will behave normally, always.
- Spellpower is over 2x the magic resistance
  - Spell **may** deal a critical hit.

Usually, the only thing that matters is that your spellpower is not 1/3 or less than the rolled magic resistance.  However, some spells will be more sensitive to magic resistance, for better or for worse.

## Schools of Magic

The schools of magic (and who can use them other than Wizard primary classes) are as follows:

- Enchantment (Spellsword)
  - Known for powerful buffing spells.

- Illusion (Nightblade, Tactician)
  - Known for clever obfuscation and confusing foes.

- Bane (Nightblade)
  - Includes debuffs, shadow and poison damage spells.

- Mental (Tactician)
  - Known for crowd control abilities.

- Primal (Wizard primaries only)
  - Known for magical attacks dealing fire, cold, and electric damage.

- Mystical (Wizard primaries only)
  - Known for magic dealing arcane damage and self-buffs for mages.

- Natural (Wizard primaries only)
  - Known primarily for healing arts but includes some high power divine damage spells as well as some poison spells.

# List of Spells

## Level 1 Spells (Available at Start)

- **Arcane Dart** (Mystical)
  - Cost: 3 MP & 5 AP
  - Effect: Deals 2-4 arcane damage per 10 spellpower cap 30.
  - Critical: Deal +5 arcane damage.
  - Range: 8 Tiles
  - *Why should I choose this spell?* Arcane Dart deals modest damage, but it is arcane damage which is rarely defended against.  Furthermore, it has a low mana and AP cost making it perfect for filling out your turn after casting more costly spells.  Additionally, against enemies with much weaker magic resistance, such as you will encounter at early levels, you will benefit from the relatively sizable critical bonus.

- **Arcane Warding** (Mystical)
  - Cost: 7 MP & 9 AP
  - Effect: Self-buff; adds 5 to dodge chance, 5% DR, and 5 magic resistance.
  - Duration: 3 Turns + 1 per 10 spellpower cap 30.
  - *Why should I choose this spell?* Arcane Warding provides some small defenses that can help you survive in earlier levels.  However, because it also grants some magic resistance, it may be relevant in higher levels when you are looking for ways to survive against powerful wizards.  

- **Mystic Shield** (Mystical)
  - Cost: 15 MP & 12 AP
  - Effect: Self-buff; grants 10 + 5 Bonus HP per 10 spellpower cap 80.
  - Duration: 5 Turns
  - *Why should I choose this spell?* Mystic Shield gives you a buffer against any damage and doesn't rely on chance to provide the protection.  While its mana cost is steep for a lower level spell, at later levels it will not be as big of an issue.  This spell stays relevant by allowing a maximum of 50 bonus HP if your spellpower is high enough.  

- **Flicker of Life** (Natural)
  - Cost: 15 MP & 9 AP
  - Effect: Healing; restores 10-20 + 2 per 5 spellpower cap 25.
  - Range: 5 Tiles
  - *Why should I choose this spell?* Flicker of Life is the first healing spell available.  It has a moderate range, but better than some higher level healing spells.  Investing in Flicker of Life will save you and your group a large amount of gold you otherwise would have spent on healing potions.

- **Singe** (Primal)
  - Cost: 6 MP & 7 AP
  - Effect: Damage; deal 2-9 fire damage + 3 per 5 spellpower cap 35.
  - Partial: Deals 1/2 damage.
  - Critical: +3 Fire damage
  - Range: 8 Tiles
  - *Why should I choose this spell?* Singe deals a moderate amount of damage for a low mana and AP cost.  It scales well into a sorcery cap of 35 and has the same nice range of Arcane Dart.  Be warned that this spell will be far less effective against fire resistant enemies or those with magical resistance.  If you attempt to use Singe against an enemy with both resistances, you will find it far less effective.

- **Chill** (Primal)
  - Cost: 10 MP & 6 AP
  - Effect: Damage, debuff; deal 1-12 cold damage + 1 per 5 spellpower cap 35.  Has a 60% chance to reduce the dodge of the target by 5.
  - Duration: Debuff lasts 2 Turns (does not stack.)
  - Range: 6 Tiles
  - *Why should I choose this spell?*  Chill is not very mana efficient for the damage it outputs, especially when compared to either Arcane Dart or Singe.  However, Chill does have a debuff that can help out physical attackers on your team (or yourself?) land blows.  Furthermore, Chill does not suffer the 1/2 damage penalty against magically resistant foes that Singe does.

- **Suggest: Laziness** (Mental)
  - Cost: 5 MP & 5 AP
  - Effect: Debuff/CC; Has a 50% chance to make the target favor attacking nearby allies instead of seeking out more distant ones.  Percent chance increases by 5% per each level you are above the foe and decreases by 10% for each level your foe is above you.  Mindless foes are immune.
  - Solo Effect: If you are alone in combat, this spell will cause the enemy to move at 75% speed for the next turn.  It follows the same chance to function but starts at 65% instead of 50%.
  - Duration: 1 Turn
  - Partial: No effect.
  - Range: 12 Tiles
  - *Why should I choose this spell?* Suggest: Laziness allows you to encourage some enemies to fight your more durable allies instead of coming after the heavy hitters in the back.  While it isn't reliable if cast once, it has no cooldown and a low MP/AP cost.  It has tremendous range so you can ensure your enemy targets someone else from a safe distance.  This spell gains benefit if you are fighting enemies that include stronger and weaker units.  You can easily CC the weaker units with this suggestion and worry about actually running away from the higher level foe.

- **Cloud Vision** (Bane)
  - Cost: 12 MP & 10 AP
  - Effect: Debuff; Causes the enemy to have a -4 to their accuracy.  Ineffective against enemies with no eyes.  
  - Duration: 5 Turns (Does not stack)
  - Partial: 1/2 accuracy penalty
  - Range: 6 Tiles
  - *Why should I choose this spell?*  Cloud Vision has a 100% chance of inflicting its status on enemies.  As long as they aren't very magic resistant you will have a moderate debuff for lower levels.  It does come with a steep mana/AP cost for what it does but the fact that it cannot fail gives you a useful tool against boss-like creatures that are immune to most status effects.

- **Zone of Silence** (Illusion)
  - Cost: 20 MP & 6 AP
  - Effect: Tactical AoE; Cause a 3x3 area to cause a dampening of sound.  Monsters will have a lower than normal chance of detecting stealthed characters in that region.  Additionally, characters wishing to enter stealth in the area may do so with the AP cost reduced by 5.
  - Range: 3 Tiles to center of 3x3 region.
  - Duration: 3 Turns + 1 per 40 spellpower cap 40.
  - *Why should I choose this spell?*  If you are capable of stealth, this spell can aid you in avoiding detection from powerful and perceptive monsters.  Additionally, you can re-enter stealth for a smaller AP cost if you are in the zone.  If you are not capable of stealth, this is purely a support spell for allied Thief primary classes, although it also benefits lesser invisibility if you have learned that spell or have such a potion.

- **Blurry** (Illusion)
  - Cost: 6 MP & 3 AP
  - Effect: Self-buff; Cause your image, sound, and smells produced to all become slightly distorted leading monsters to find you harder to target precisely.  Dodge +5 + 1 per 10 Sorcery cap 30.
  - Duration: 1 Turn (does not stack)
  - *Why should I choose this spell?*  Blurry grants a modest bonus to your dodge but does so with very little AP cost.  This allows you to prepare for an anticipated attack the coming turn without taking away from your other activities.  That doesn't mean that Blurry should be used constantly -- because it only lasts the coming turn, it should be used when you think it is likely that a monster will target you with a physical attack.

- **Lesser Weapon Enhance** (Enchantment)
  - Cost: 12 MP & 5 AP
  - Effect: Buff; Enhance the effect of your, or your ally's, weapon(s) to become more accurate and deal more damage on a critical hit.  +3 Accuracy + 1 per 10 spellpower cap 30, +5% critical damage + 2% per 10 spellpower cap 30.
  - Duration: 3 Turns + 1 per 10 spellpower cap 30.
  - Range: 3 Tiles
  - *Why should I choose this spell?*  Lesser Weapon Enhance grants a little bonus accuracy which will help against very agile opponents, especially if you or your targeted ally has a rather inaccurate attack.  This works well in conjunction with special attacks that have an accuracy penalty.  It will also work well with attacks that have a high critical hit chance.  While the effect is modest, casting this spell does not take up a large amount of AP.  If buffing your allies is a priority, you could boost your entire team in a single turn if they are close enough.  

- **Lesser Flaming Weapon** (Enchantment)
  - Cost: 15 MP & 8 AP
  - Effect: Buff; Enhance the effect of your, or your ally's, weapon(s) to deal 1-8 +1 per 20 spellpower cap 20 bonus fire damage.  
  - Duration: 2 Turns + 1 per 10 spellpower cap 30.
  - Range: 3 Tiles
  - *Why should I choose this spell?*  Lesser Flaming Weapon costs more MP, AP, and lasts fewer turns than Enhance Weapon.  However, it adds an elemental effect to a physical attack which may help against enemies with high DR.  Furthermore, because it affects all equipped weapons, dual-wielding allies will gain double the benefit.

## Level 2 Spells

- **Arcane Cross** (Mystic)
  - Cost: 1 MP & 15 AP
  - Effect: AoE; Deals 2-6 + 2 per 10 spellpower cap 40 arcane damage to everyone in a cross shape.
  - Range: 8
  - *Why should I choose this spell?*  Arcane Cross has a tiny mana cost and excellent range.  It can harm up to five targets if they are lines up correctly (not allies).  While it costs a massive amount of AP and deals little damage, it is perfect as an opening move when enemies are too far away for your closer spells to reach them -- and it leaves you with basically full mana for when they enter that range.

- **Hovering Shield** (Mystic)
  - Cost: 8 MP & 6 AP
  - Effect: Self-buff; Gives the caster a +12 + 1 per 10 spellpower cap 50 bonus to dodge against ranged attacks.  
  - Duration: 5 Turns
  - *Why should I choose this spell?*  Hovering Shield helps wizard classes defend against ranged attacks, against which they are naturally very vulnerable.  It gives a large amount of dodge that scales slightly as you level up.  It costs little by the way of MP and AP and lasts a moderately long time.  

- **Stone Guard** (Natural)
  - Cost: 20 MP & 9 AP
  - Effect: Buff; Gives the target +10% DR and +10 Poison Tolerance.  Does not stack with other "stone" DR buffs.
  - Duration: 4 Turns + 1 per 20 spellpower cap 40.
  - Range: 4 Tiles
  - *Why should I choose this spell?* Stone Guard gives a large boost to DR, especially for a level 2 spell.  It is very useful against enemies that have a natural poison on their attacks.  While the mana cost is great, it can save you mana in the long run by preventing poison damage in the first place.

- **Infection** (Natural)
  - Cost: 7 MP & 6 AP
  - Effect: DoT; Deals 6-8 + 3 Poison Damage per 10 spellpower cap 70 each turn against the target foe.
  - Duration: 3 Turns + 1 per 50 spellpower cap 50.
  - Range: 1 Tile (melee)
  - Poison Rating: 35
  - *Why should I choose this spell?* Infection deals very high, well-scaling damage spread over the course of 3 or 4 turns.  It costs relatively little MP and AP for the amount of damage it will deal throughout its course.  Its two biggest drawbacks are its melee range which is dangerous for most casters, and the fact that it can be resisted through both magic resistance and poison resistance.  However, it should be noted that it has a very high poison rating for this level making it extremely unlikely that will occur.

- **Shock** (Primal)
  - Cost: 13 MP & 7 AP
  - Effect: Damage; Deals 15-22 + 2 per 10 spellpower cap 30 electric damage to the target.
  - Partial: 1/2 Damage
  - Cooldown: 1x/Turn
  - Range: 2 Tiles
  - *Why should I choose this spell?* Shock deals a large amount of electric damage all at once.  It does have several issues though.  It has very poor range, it can be partially resisted, and it can only be cast once a turn.  All the same, it does have its uses for a non-melee wizard.  If an enemy closes the distance with you, on your turn you might Shock them for a large amount of damage before retreating.

- **Temperature Control** (Primal)
  - Cost: 8 MP & 10 AP
  - Effect: Buff; Grant +15% Fire and Cold Resistance to the target.
  - Range: 6 Tiles
  - Duration: 6 Turns + 1 per 50 spellpower cap 50.
  - *Why should I choose this spell?* Temperature Control gives a moderate boost to common sources of elemental damage.  Because it lasts a long time and has decent range, you can apply it from a safe distance and not have to worry about staying nearby your fighters to reapply it.

- **Stutter** (Mental)
  - Cost: 14 MP & 9 AP
  - Effect: Debuff; Target has a 10% chance to fail when casting a spell and has -5 spellpower.
  - Range: 6 Tiles
  - Duration: 5 Turns
  - *Why should I choose this spell?* This is a good anti-caster spell; in fact, it has no use against non-spellcasting monsters.  While the percentage chance to fail is nice, the penalty to spellpower makes it easier to resist the 90% of the spells that make it through.  Because this is a debuff, it benefits the entire party instead of one person that you might suspect will be the target of a magical attack.  Notice that this spell has no partial resistance -- this is good as many monsters that cast spells will have some magical resistance.

- **Suggest: Cowardice** (Mental)
  - Cost: 9 MP & 10 AP
  - Effect: CC; Target will attempt to flee from players.  If the monster ends its turn within attack range of a player it will still attack.  Does not affect mindless monsters, monsters of large or huge size and has a 80% chance to affect monsters of same level to the caster.  Chance increases by 5% per level above the target, and -10% per level below the target.
  - Range: 5
  - Duration: 1 Turn
  - Partial: No effect
  - *Why should I choose this spell?* Suggest Cowardice forces the monster to run away before attempting to attack.   If the monster has no melee attacks, this can frequently result in the monster wasting its turn out of range of attacking anyone.  Note, however, that it will fail if partially resisted and cannot affect large or huge monsters.

- **Pit** (Illusion)
  - Cost: 8 MP & 5 AP
  - Effect: Tactical; Cause all enemies to believe a bottomless pit exists on a currently unoccupied tile.  Monsters will take less direct paths when trying to move around that location and will not consider it when choosing a point to attack from.  Some monsters may not be affected.  If a player ends his/her turn on that tile, the effect is dispelled.
  - Cooldown: 1 Turn
  - Range: 5 
  - Duration: 4 Turns
  - *Why should I choose this spell?* Pit can create or even close off choke points to prevent monster advancement or perhaps monster retreating.  It can also be used to slightly slow down a monster that must now spend part of its movement walking around the pit.  Because the duration is longer than the cooldown, a small blockade could be maintained with two adjacent pits.

- **Smoke Screen** (Illusion)
  - Cost: 18 MP & 6 AP
  - Effect: AoE Tactical Buff; A 1x4 row of tiles will become covered in smoke, causing players and monsters that end their turns in those tiles to have a +10 to dodge chance.
  - Cooldown: 1 Turn
  - Range: 4 
  - Duration: 2 + 1 Turn per 15 Spellpower cap 45
  - *Why should I choose this spell?* Smoke Screen can buff an entire party if you maintain a 1x4 formation.  It can be used to help a retreating party member take respite from a monster or protect a couple of your ranged allies protect themselves from enemy missiles.  Beware that monsters ending their turns in the smoke will gain the same benefit.

- **Shrink** (Enchantment)
  - Cost: 10 MP & 4 AP
  - Effect: Debuff; Lowers target attack power by 10% and DR by 10%. Small creatures are immune.
  - Cooldown: 1 Turn
  - Range: 4
  - Partial: No effect
  - Duration: 2 + 1 turn per 20 spellpower cap 40.
  - *Why should I choose this spell?* Shrink reduces both the offense and defense of all but the smallest enemies.  It has a small AP cost and a reasonable mana cost for its effect.  It does have a cooldown however, meaning you cannot shrink all of your foes inside of a single turn.  Additionally, be aware that it does nothing if the enemy partially resists.

- **Lesser Frost Weapon** (Enchantment)
  - Cost: 17 MP & 8 AP
  - Effect: Buff; Enhance the effect of your, or your ally's, weapon(s) to deal 4-6 bonus cold damage. Additionally, attacks with this weapon have a 15% chance on hit to reduce movement speed by 25% and dodge rating by 2.  
  - Duration: 2 Turns + 1 per 10 spellpower cap 30.
  - Range: 3 Tiles
  - *Why should I choose this spell?* Lesser Frost Weapon will serve the same purpose of other weapon elemental enchantments but has the additional benefit of giving a chance to make a target less mobile and slightly easier to hit.  This chance is per hit so a person wielding two weapons at once will have double the chance if both weapons hit.

# Discussion

2. What method of learning spells should we implement?  Options Devin has thought of:
	- Learn via levelup: Spells are either chosen or preset and are given during certain level-ups.
	- Learn via spellbook: Most spells are found in the dungeon and are memorized via spellbook, exhausting the spellbook.
	- Wands only: Most (all?) spells are performed via magic wand and no inherent spells are bestowed upon the character.

Kyle: I hate the wands only idea.  When my character gains an ability that makes the game fun, I don’t want to face losing the source of that fun when I run out of charges.  I want the game to progress, adding to the options for my fun rather than me having to give up things that I liked.  As for levelup or spellbook, random consumable spellbooks may never give the player a spell he likes, and discourage him from playing further.  Allowing the player some choice in what he gets first facilitates fun, and gets him invested in his character.  Not that spellbook mechanic couldn’t be tweaked to support these ideals, but I think levelup best lends itself to what I think would work best.

Josh: I have to agree about the permanent learning.

Devin: I agree with levelup spells overall.  However, it might be neat to have a small number of spells only found in spellbooks.  However, that would involve implementing spellbook learning for only a rare chance of finding spells that way... it might not be worth the time invested coding.

Colton: Definitely should be mostly player-chosen on leveling up, and permanent.  I’ve never cared much for spellbooks, but am not against them either, but they should be utility spells, not the main spells.