# Overview

Here is a partial list of known issues.  Please check here for an issue before submitting an Issue in github or emailing me about it.  I'll try to update this frequently.

**If something is listed as fixed, it means that the next beta release has the issue fixed, not what you are currently running.**

## Starting

- Starting gear is not given as recorded in the wiki.  The wiki is incorrect in this instance.

## Inventory

- It is currently impossible to equip your left hand's ring. (FIXED)

- Sometimes, when attempting to destroy an item from your inventory, it will "jump" to the bottom of your inventory instead of being destroyed.  If you can figure out when/why it does this, let me know!

- When unequipping a shield or weapon, both items are unequipped.  This is probably not a bug we're going to fix before release.

- It is currently not possible to equip a one-handed exclusive weapon with a shield.  This is not intentional. (FIXED)

- Items that add HP or MP do not correctly display their changes on the UI immediately and start you in combat with HP and MP levels below maximum. (FIXED)

- AP losses due to armor tolerance penalties or burden are not correctly updating with the UI. (Partly Fixed)

- Items that have HP Regeneration crash the game. (FIXED)

## Combat

- Traps have all kinds of issues regarding where you can and cannot place them.  That'll be getting fixed up in the next few days.

- Low level monsters will sometimes join higher level battles (a level 1 monster joining with a level 6 group for example.) (FIXED)

- Monsters will often cast the same debuff spell on you repeatedly, even after you already have the debuff.  This is not intentional. (The blue ghosts do this all the time.)

- Monsters stupidly walk in a straight line to reach you but will not walk around obstacles.

- If your turn doesn't seem to end properly you probably have a move tile remaining or some AP left over (but not enough to use any of your moves.) Force the turn to end with the N key.

- Entering Combat on a pane switch will sometimes result in a crash.  (If you can identify the circumstances under which it does crash vs. when it doesn't, that'd help!)

- Any abilities that rely on having a two-handed weapon (of any kind) equipped do not work. (FIXED)

- Sometimes (in multiplayer only?) monsters will die twice, granting double the rewards at the end of combat.

- Stun does not work (on monsters or players.) (FIXED)

## Overworld

- Monsters cannot initiate combat with players.

- Any pane loaded previously will not having moving monsters on it after loading a saved world.

- Houses/Towns aren't interactable (not a word).

- Treasure chests sometime cause the game to hang.  PLEASE REPORT any instances of this with as much context information as you can give me.

## Multiplayer

- UI doesn't always update AP, HP, MP, or level correctly after a levelup or when joining an existing battle.

- Players start the game stacked on top of each other.

- Most 'white' messages in the console print to all players in combat, not just the one that should receive them.  (Such as 'no target selected' messages.)

## Spells

- Zone of silence has not been implemented

- Haunt incorrectly applies its DoT even if it is partially resisted. (FIXED)


## Class Specific

### Spellsword

- Blades of reduction tooltip does not display fire vulnerability. (FIXED)

- Focal Point doesn't display bonus damage in the text box when triggered. (FIXED)

- Lasting Enchantment isn't affecting Weapon Enhance. (FIXED)

### Thief

- Far-Sighted-Focus causes the game to crash when it wears off.  (FIXED)