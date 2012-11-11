The following are questions that currently need to be discussed (regarding game rules).

# Questions that need to be integrated into an article

- How should monster and character orientation be handled?  Will we be able to find enough sprites to indicate which way a character or monster is facing?  (We can dumb down a couple of existing abilities that require this if it ends up being too much of a hassle.)
  - Colton:  If we don't have enough sprites, we photoshop arrows on top of the sprites to indicate orientation.  Doable, no need to dumb down.
  - Kyle: Photoshop?  Just draw it with the engine.  Place the top half the top half of a circle, then the character (so that it's drawn over part of the circle), then the bottom half of the circle.  Keeps the number of sprites down, and reduces the amount of work it takes to add new sprites to the system.

# Current Issues and Resolutions

- We have too complicated of a spell system.  It won't fit in a UI easily, it will be tough to find enough icons for it, and early spells aren't necessarily useful at later levels.
  - Devin's Fix: Spells are going to be reworked.  Spells fit into one of five tiers.  When you choose one or more spells on levelup, you must select from only one tier of spells.  Once you have passed up a tier, you select from the next tier and cannot look back.  
  - Changes: Total # of spells is being reduced from 100 ~ 150 spells down to about 70.  Starting spells for every class are being automatically selected (I will choose them.)  Wizard primaries start with 3 spells, not 4.  Wizard primaries select two spells only on odd levelups.  Otherwise they select only one spell, like the Wizard secondaries.  I am going to rework spells such that they are all distinct enough to allow me to make them scale appropriately.
  - Additional: I am going to rework the status effects that spells cause such that we can combine them into fewer statuses of varying strengths.  This will simplify the complexity of the game mechanics somewhat but will definitely help the UI issues.  