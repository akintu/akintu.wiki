The following are questions that currently need to be discussed (regarding game rules).

# Questions only listed here at the moment

- **The class system revision, if accepted, would remove the need for this question.** Should the [[Barbarian]] and the [[Fighter]] class be combined?  As it is, the two classes feel like two different specs of the same class instead of two totally different character types.  The abilities could be merged (there was some cross-over anyway.)

# Questions that need to be integrated into an article

- How should monster and character orientation be handled?  Will we be able to find enough sprites to indicate which way a character or monster is facing?  (We can dumb down a couple of existing abilities that require this if it ends up being too much of a hassle.)
  - Colton:  If we don't have enough sprites, we photoshop arrows on top of the sprites to indicate orientation.  Doable, no need to dumb down.

- Should characters be able to switch weapons in combat?  Should they be able to concurrently wield ranged and melee weapons?  What penalty, if any should the players have when switching weapons in combat?  An AP cost?
  - Colton:  Don't care.  Don't care.  There should be a penalty.  Perhaps a whole turn.  Don't care.
  - Devin: We are probably going to have primary and secondary weapons available for automatic switching and no switching beyond that.

# Misc

- I need to clear up the difference between a couple identically named mechanics...  

Strength fuels a derived statistic "Bonus physical damage" which is applied in some fashion to almost all ranged and melee attacks.  A smaller weapon such as a dagger might only give you 25% of that bonus damage, while a greatsword might give you 125%.  That damage is applied as a range of numbers from 1/2 to the full number listed.

Now, the bonus damage rolled at this point needs a name.  It is modified by many abilities such as Mighty Blow (see: [[Fighter]]) which adds 40% to that bonus damage rolled.  Note that this happens multiplicatively.  Let's go through a couple of examples to clarify what this does and does not mean.  For both examples, the character will use a fictional ability called Devin Strike that gives +400% bonus to strength contributed damage, and is equipped with a greatsword and magical bracers that increase all damage by 10%.  We will assume the character always hits his target.

Example: Greatsword deals 20 damage on its base damage roll.  The character has a bonus damage stat of 10.  Greatswords contribute 125% of this bonus damage to hits.  Thus the bonus damage is a roll between 6 and 12.  Lets say an average value of 9 was rolled for this bonus damage.  Devin Strike lends +400% to this  roll, making the bonus damage total a ceil(9 * 5.00) = 45.  The overall damage is now a 65.  The bracers will now come into play and add 10% making the final damage ceil(65 * 1.10) = 72 damage.

Example of how it **doesn't** work: Greatsword deals 20 damage on its base damage roll.  The character has a bonus damage stat of 10.  Greatsword contributes 125% of bonus damage to hits.  Devin Strike (incorrectly) adds 400% to this percentage, leaving the greatsword contributing 525% of the bonus damage stat.  The roll is between 26 and 52.  An average value of 39 happens to be rolled for this bonus damage.  Total damage is now 59.  Bracers then add 10% making the total damage ceil(59 * 1.10) = 65 damage.

Another example, using a dagger with 25% contribution and Devin Strike still...

**Works this way**
Dagger deals 6 damage.  Bonus damage stat of 16.  Range of bonus damage = 2 to 4.  Rolls average of 3.  +400% = 12.  Total = 18, +10% bracer bonus = 20.  

**Doesn't work the following way**
Dagger deals 6 damage.  Bonus damage stat of 16.  Range of bonus damage due to Devin Strike = 42 to 84.  Rolls average of 63.  Total = 69.  +10% bracer bonus = 76.   

As you can see, the difference is more dramatic when the %strength contribution is smaller from the weapon.  Here is what I need:

- A name for the bonus damage derived stat (from strength).
  - Colton:  Perhaps just "Might"?  Or you could just call it bonus physical damage.  As opposed to base physical damage.  I are bad at names.
  - Devin: Let's use Might for this bonus damage stat.

- A name for the %contribution of the previous item from weapons.
  - Colton:  Might utilization (or synonym to utilization)
  - Devin: I recall that I used the word "Force" for this once.  Let's use that.

- A name for the %bonus to the previous item primarily from skills.
  - Colton:  Might bonus
  - Devin: I think "Force Bonus" would be the most accurate term.

- Possibly a name for overall damage contribution, including base weapon damage. (It came from the Bracers in those examples.)
  - Colton:  Could write it in average damage per hit, or just write it as "+2-4 Might damage" or something.
  - Devin: I'll stick with +overall damage for now as it is more accurate.