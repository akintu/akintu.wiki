# Overview

To be entered in later...

# Concrete Properties

Base Damage: A range of values rolled for on a hit.

Base Critical Chance: An unadjusted chance to hit critically, modified by attacker and defender stats.
	
Critical Multiplier: The amount the adjusted damage is multiplied by to determine critical damage on a successful critical hit.

One handed/Two handed: Whether the item requires one or two hands to wield.
Required Strength: The minimum amount of strength needed to equip the weapon.

Accuracy Modifier: Any adjustment to the chance to hit (frequently will be zero.)

Range: The distance this weapon may be fired from (range=1 for melee attacks.)

Force: A multiplier for the bonus damage granted via the Strength attribute.  A dagger may only have 50% of the “standard” bonus damage, a shortsword 85%, a mace 100% and a greatsword 125%, for example.  Thus if your strength gave you a derived bonus physical damage of +4, a dagger only gets to use +2, a mace +4 and a greatsword +5.  I would prefer this be a range actually.  Thus a +4 damage is actually a roll between 2 and 4 added to the damage from the base damage roll.

# Needs Discussion...

Physical Type: Bludgeoning, Piercing, Slashing.  Different physical types are more or less effective against particular monsters.  Most enemies are equally affected by each.

Material Type: Something like Steel, Iron, Bronze, Silver, Dragonbone etc.  Determines the ability to overcome particular extreme physical damage immunities from rare monsters/bosses.  Example, a werewolf has a 10% DR to begin with, which could be reduced by a mediocre magical weapon with a DR reduction of 10 or more.  But the werewolf also has a multiplicative special DR of 60% against everything not made of silver (or better?) materials.  Thus, attacking with a steel broadsword with no magic that dealt, say, 20 damage, 18 gets through standard DR, and then 7 gets through the second damage resistance.  “floor(20 * 0.9 * 0.4)”

Weapon Block/Parry: Either a bonus to armor class or a separate % chance to avoid damage against melee attackers.  Many weapons wouldn’t have this, and those that did would only have a small amount.

Kyle: I like weapon block / parry.  Base critical chance makes more sense to me as a character property that every weapon inherits than as a property unique to each individual weapon.  I think I like having those three types of physical damage, but I think if most enemies weren't equally affected, I wouldn't like it so much.  But having occasional enemies that will provide a challenge to particular weapon wielders intrigues me.

On material type however, the given example of silver vs. Werewolves is the only example I could think of where that behavior makes sense to me.  Nobody's more vulnerable to iron than steel due to innate weapon properties, other than which weapon is stronger and faster or hits harder.  I like the idea, I just can't flesh it out in my mind.

Devin: Agreed regarding material type.  Agreed regarding blunt/slashing/piercing.  Weapon block/parry would be easy.  What would you think about base critical chance being character specific but the multiplier mostly weapon specific?

Kyle: Sounds reasonable.