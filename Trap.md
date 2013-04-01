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

- **Dart trap (Standard)**: 
  - Effect: Five darts are launched at player (instantaneously).  Individually, they can be dodged via [[trap evade]].  If all 5 hit, total damage dealt is more than bear trap.  If you have good trap evade, it is much less threatening than the bear trap.
  - Trap Rating: Medium to avoid (x5), High to disarm
  - Rarity: Common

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

- **Mana siphon**:
  - Effect: All mana depleted.  *Sucks to be a wizard-secondary that engages in combat before regenerating at least some mana!*
  - Trap Rating: Very High
  - Rarity: Rare

## Disarming Traps

A trap can be disarmed by a [[Thief]] skill *Disarm Trap* after the Thief has become aware of the trap.  The  Thief must be adjacent to any part of the trap to be able to disarm it.  Failure to disarm a trap has no penalty other than a [[noise]] factor.  The difficulty of doing so is determined by the [[Cunning]] and level of the player, and the [[Trap Rating]] and level of the trap.

- Chance of Success: 55% + (5 * (Thief Level - Trap Level)) + (2 * (Cunning - Trap Rating))
- Maximum chance of success: 95%    
