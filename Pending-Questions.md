The following are questions that currently need to be discussed (regarding game rules).

# Questions embedded in existing articles

[[Death Penalty (Softcore)]] -- Moved

[[Level up]] -- Moved

[[Cursed Items]] -- Moved

# Questions only listed here at the moment

- **The class system revision, if accepted, would remove the need for this question.** Should the [[Barbarian]] and the [[Fighter]] class be combined?  As it is, the two classes feel like two different specs of the same class instead of two totally different character types.  The abilities could be merged (there was some cross-over anyway.)

- **Moved** How should stealth out of combat be handled?  Can rogues sneak by monsters, start combat in stealth, start combat adjacent to enemies?
  - Colton:  If stealthed outside of combat, AI won't move towards the player unless they can detect them.  Originally I was thinking that we force combat if you get adjacent to an enemy, so we can have choke points.  But we can just generate locked doors with a key on the monster to force combat.  If you get into combat while in stealth, you will be spawned randomly on the battlefield just like normal, except you'll be in stealth.

- **Moved** How should buffing spells out of combat be handled?  Can wizards enter combat with all of their most powerful buffs already in place?  Is there an out of combat real time limit for each buff?  Is there a hard cap on how many buffs a player may enter combat with?
  - Colton:  For simplicity and balance, I think there should be no out-of-combat buffs.  Perhaps we make the buffs a little stronger since they have to use action points to cast them at the beginning of battle?

- **Moved** Should we have activities such as picking locks, disarming traps, exploring etc. give experience as well as killing monsters?  If so, should the benefit of a rogue disarming a trap grant the experience to the entire party?  Should we have locks at all?
  - Colton:  We will definitely have locks, I don't know about lock-picking, though.  As far as experience goes, I think it would be cool to have experience completely shared among your party as long as you were within 2 (arbitrary) screens of each other.  Monsters would be scaled up enough that hopefully they wouldn't be able to both be winning battles at the same time, they'd have to cooperate.  But I always hated getting experience differences with your friends while playing co op.


# Questions that need to be integrated into an article

- How should monster and character orientation be handled?  Will we be able to find enough sprites to indicate which way a character or monster is facing?  (We can dumb down a couple of existing abilities that require this if it ends up being too much of a hassle.)
  - Colton:  If we don't have enough sprites, we photoshop arrows on top of the sprites to indicate orientation.  Doable, no need to dumb down.

- Should characters be able to switch weapons in combat?  Should they be able to concurrently wield ranged and melee weapons?  What penalty, if any should the players have when switching weapons in combat?  An AP cost?
  - Colton:  Don't care.  Don't care.  There should be a penalty.  Perhaps a whole turn.  Don't care.
  - Devin: We are probably going to have primary and secondary weapons available for automatic switching and no switching beyond that.

- Should we have races that are more powerful than others but require them to have more experience to level up?
  - Colton:  I vote no.  Really difficult to balance.  Racials should be very limited in scope.
  - Devin: Let's plan on keeping it simple then.


# Misc

- I will switch to using the term armor penetration instead of damage reduction reduction, as Kyle suggested.  If you find a place where it is unclear what is meant possibly due to the use of the former term, please let me know and I'll fix it and clear up the language.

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