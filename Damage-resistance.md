# Overview

Damage resistance (DR) is a percentage of incoming physical damage a player or monster ignores.  DR is primarily granted by armor, with heavier armor granting higher DR.  DR may also be granted by buffing spells and potions as well as some abilities.  Effective DR is reduced by [[Armor Penetration]] on weapons and that granted by a high [[Cunning]] attribute.  Effective DR cannot exceed 80%, but DR above 80% provides a buffer against [[armor penetration]].  

## Examples

- Example A: Standard DR use
  - Player has 50% DR
  - Monster has 0% Armor Penetration
  - Monster deals 50 damage to player
  - 50 - 50% = 25 net damage dealt to player.

- Example B: Effective DR Cannot exceed 80%
  - Player has 90% DR
  - Monster has 0% Armor Penetration
  - Monster deals 50 damage to player
  - 50 - 80% = 10 net damage to player.

- Example C: Armor Penetration reduces EDR
  - Player has 50% DR
  - Monster has 20% Armor Penetration
  - Monster deals 50 damage to player.
  - 50 - (50 - 20)% = 35 damage dealt to player.

- Example D: DR above 80% protects against penetration
  - Player has 105% DR
  - Monster has 20% Armor Penetration
  - Monster deals 50 damage to player.
  - DR reduced by 20 for this attack: 105 - 20 = 85 DR
  - 50 - 80% = 10 damage dealt to player.

- Example E: DR cannot be reduced below 0%.
  - Player has 10% DR
  - Monster has 20% Armor Penetration
  - Monster deals 50 damage to player
  - 50 - 0% = 50 damage dealt to player (not 50 + 10% = 55)
 