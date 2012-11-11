# Torrent with Ally movement

The original torrent moved allies across the battlefield if they were the first thing in the line of fire.  This presented some implementation (and trolling) issues, but might be fun if we have time and complexity to spare.

# Idea in progress (do not delete)

## Abilities redux

Each class still selects one passive ability, renamed: "Trait" per levelup.  A character can have up to 5 different traits.  Each trait has 4 ranks.  Upon leveling up, if a character has a free trait slot and has at least one filled (which will be the case beyond level 2's levelup), they can either fill the free trait slot with another trait, or upgrade an existing trait.  Higher ranks of traits become available at the following levels:

- Trait Rank Levels
  - Rank I: Level 2
  - Rank II: Level 4
  - Rank III: Level 6
  - Rank IV: Level 8

However, every trait is available for selection at level 2.  Every base class will have 9 traits total.  So hybrid classes will be choosing from 20 traits total, doubled classes will be choosing from among 10 traits total.  The term **"Core Passives"** will be reserved for core class passives that are not selected.  **"Unique Passives"** will be reserved for combination passives.

Classes will have active **"Core Abilities"** that are given upon levelup still.  There will be fewer of them than I had originally planned, however.  **"Skills"** will be the reserved term for abilities selected on levelup.  Fighters, Rangers, and Thieves will have 15 skills each to choose from but they are unlocked at different levels.  Wizards will have 8 skills to choose from their pool.  

### In Summary

- **Traits** are passives chosen on every levelup.  You can have up to 5 different traits, and they can be upgraded a total of 3 times each.
- **Skills** are active abilities chosen every 2, 3, or 4 levels from the Core classes' pools.
- **Core Abilities** are active abilities automatically granted based on your base class(es).
- **Core Passives** are passive abilities automatically granted based on your base class(es).
- **Unique Passives** are passive abilities automatically granted based on your combination class.
- **Unique Abilities** are active abilities automatically granted based on your combination class.

- **Totals**
  - 9 Traits per base class (36 total)
  - 15 Skills for F/R/T and 8 for W (53 total)
  - Roughly 6 Core Abilities for F/R/T and 3 for W (19 total)
  - Roughly 6 Core Passives for each class (24 total)
  - Roughly 16 Unique Passives for each combination (256 total)
  - Roughly 12 Unique Abilities for each combination (192 total)
  - Exactly 70 Spells (70 total)
  - Devin gets to Theorycraft 650 different things!!!

- **Icons Needed**
  - Traits, Core Passives, and Unique Passives do not need to have unique icons.  We can reuse others.  Also, unique ability icons can be reused by other combination's unique abilities because you'll never have a single combination choosing from between them.
  - Traits, Core Passives, Unique Passives (40 icons?) + 53 Skills Icons + 19 Core Ability Icons + 60 Unique Ability Icons + 70 Spell Icons = about 240 ~ 250 separate icons in total!!
  - Keep in mind for our project we will probably only need to focus on something like levels 1-8 if we get pretty far, so we only need about half of those, but that's still ~125 icons.

## Spell system redux
- Spells per tier:
  - Tier 1: 16 (6 from specialized schools)
  - Tier 2: 14 (4 from specialized schools)
  - Tier 3: 14 (4 from specialized schools)
  - Tier 4: 13 (3 from specialized schools)
  - Tier 5: 13 (3 from specialized schools)
  - Total: 70 spells.

A Wizard primary would have 7/10 spells from tier 1, 6/10 from tiers 2-5.  Total spells: 31.  A Wizard secondary would have 4 spells from every tier, total spells: 20.  That's plenty of specialization within a class.

I have to select these still: Battle Mages will start with 2 short range spells, and 1 defensive spell.  Tricksters will start with 1 defensive spell, 1 healing spell, and one long range attack spell.  Arcane Archers will start with 1 healing spell and two long range attack spells.  Sorcerers will start with 1 debuffing spell, 1 long range attack spell, and 1 defensive spell.  The Wizard secondaries will each start with one spell from their exclusive schools of magic.

Spell damage scales as +X% per 5 spellpower.
Spell turns scale as +X per 5,10,15 or 20 spellpower. (may have caps)
Spell resistance is still spell by spell.
Spell critical is still spell by spell but is typically now +X% not a flat amount.

Spell chances to affect... follow different patterns with a base amount, a max, a %level above, a %level below, and a size gradient.  Chance and Size Gradient are combined in a spell description to determine the overall chances.

- Chance: **Reliable**
  - Base: 80%
  - Max: 100%
  - %Level above player: -5%
  - %Level below player: +10%

- Chance: **Frequent**
  - Base: 60%
  - Max: 90%
  - %Level above player: -5%
  - %Level below player: +5%

- Chance: **Occasional**
  - Base: 50%
  - Max: 80%
  - %Level above player: -10%
  - %Level below player: +5%

- Chance: **Unlikely**
  - Base: 30%
  - Max: 70%
  - %Level above player: -10%
  - %Level below player: +5%

- Chance: **Rarely**
  - Base: 15%
  - Max: 50%
  - %Level above player: -10%
  - %Level below player: +5%

- Size Gradient: **Bigger Bonus**
  - Huge: +15%
  - Large: +10%
  - Medium: -10%
  - Small: -50%

- Size Gradient: **Smaller Bonus**
  - Huge: -50%
  - Large: -10%
  - Medium: +10%
  - Small: +25%
