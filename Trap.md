# Overview

Traps are hidden objects that either deal damage, or give a timed debuff (or both) to the player that walks over them.  The [[Ranger]] primary class can set traps in combat.  Those traps will only harm monsters, even if a player walks over the trap or ends his turn on it.  Traps encountered in either the overworld or in combat are possible to evade via [[Trap Evade]].  

## Properties of Traps

Traps, when encountered by players in the overworld, are hidden objects. Like all hidden objects, they have a difficulty to detect rating that must be matched by a player's [[Awareness]] attribute to be detected.  How difficult a trap (or any object) is to detect is completely dependent on a random factor and the general level of the dungeon/area it is located in. 

Traps also have a trap rating which determines how hard they are to [[Trap Evade]].  The trap rating is also used to determine how tough they are to disarm.

Finally, traps have their actual effect (such as fire damage dealt, or poison debuff coupled with poison rating.)  Note that if a trap deals a poisonous damage or effect, it still needs to overcome the target's [[poison tolerance]].

## Overworld Trap Types

- **Bear trap**
  - Effect: Physical damage (Moderate)
  - Trap Rating: Low
  - Rarity: Common

- **Snake pit**: 
  - Effect: Physical damage, additional damage if wearing armor (the heavier the worse it is), automatic application of [[poison]] debuff with a very high poison rating, spawns a [[snake]] or [[fire snake]].
  - Trap Rating: Medium
  - Rarity: Uncommon

- **Trap door**: 
  - Effect: Only appears in dungeons.  Transports player to next lower dungeon level and deals flat damage from the fall. Characters with heavier armor take more damage than those with lighter armor on.  Lowers maximum AP by 2 due to injured leg(s).
  - Trap Rating: Low
  - Rarity: Uncommon

- **Dart trap (Standard)**: 
  - Effect: Five darts are launched at player (instantaneously).  Individually, they can be dodged via [[trap evade]].  If all 5 hit, total damage dealt is more than bear trap.  If you have good trap evade, it is much less threatening than the bear trap.
  - Trap Rating: Medium to avoid (x5), High to disarm
  - Rarity: Common

- **Dart trap (Poisonous)**:
  - Effect: Same as standard dart trap but each dart has a chance to apply a poison from the *snake pit* list (each dart carries the same poison.)
  - Trap Rating: Medium to avoid (x5), High to disarm
  - Rarity: Rare

- **Fire trap**: 
  - Effect: Fire damage
  - Trap Rating: Medium
  - Rarity: Uncommon

- **Ice trap**:
  - Effect: Ice damage, Applies -1 movement tiles per movement if ice resist is less than 40% (and the trap isn't avoided.)
  - Trap Rating: High
  - Rarity: Rare

- **Lightning trap**: 
  - Effect: Electric damage, also applies a penalty to overworld vision and Awareness that cannot be avoided even if the trap is.
  - Trap Rating: Medium (but cannot avoid flash unless disarmed)
  - Rarity: Rare

- **Quicksand**: 
  - Effect: Stuck!  Every attempt to move rolls against your [[trap evade]] to see if you can get out.  You have between 5 and 10 chances to escape before you're fully engulfed in the quicksand and die.  The number is randomly determined for each individual instance of quicksand.  A magic rope might come in handy here...
  - Trap Rating: N/A (and cannot be disarmed)
  - Rarity: Rare (only found in outdoor areas.)

- **Mana siphon**:
  - Effect: All mana depleted.  *Sucks to be a wizard-secondary that engages in combat before regenerating at least some mana!*
  - Trap Rating: Very High
  - Rarity: Rare

- **Cursed ground**:
  - Effect: Randomly applies one [curse](Curses).
  - Trap Rating: Very High
  - Rarity: Rare

## Disarming Traps

A trap can be disarmed by a [[Thief]] skill *Disarm Trap* after the Thief has become aware of the trap.  The  Thief must be adjacent to any part of the trap to be able to disarm it.  Failure to disarm a trap has no penalty other than a [[noise]] factor.  The difficulty of doing so is determined by the [[Cunning]] and level of the player, and the [[Trap Rating]] and level of the trap.

- Chance of Success: 15% + (5 * (Thief Level - Trap Level)) + (2 * (Cunning - Trap Rating))
- Maximum chance of success: 95%    

***

I assume "can be partially resisted" is okay to be removed as player elemental resistances cannot pass 80% so they won't be immune, but they won't resist it at all if they don't have that kind of resistance.  

That said, should the physical damage ignore armor's damage resistance?

Oh, and trap evade is composed by Dexterity and Cunning, so I think it fits the role you were thinking of for Dart Traps, but we'll roll it five times instead of one.

Kyle: Yeah, I don't have a firm grasp on all the stats we have and how they all interact yet, so your pass over these is exactly what I was counting on.  But I got some ideas down, and apparently was able to communicate them well enough for you to flesh them out accurately.  Thank you!  I wasn't sure about the possibility for partial resistance or not (or full resistance), so yes that's OK to remove.  I wouldn't have physical traps ignore armor.  (Damage resistance = armor, just as Damage reduction reduction = Armor penetration)  After all, the bear trap would hurt a mage wearing a fancy robe a lot more than a Spellsword in full plate.  And yes, I should've just said Trap Evade instead of specifying Cunning and Dex.