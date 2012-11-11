# Torrent with Ally movement

The original torrent moved allies across the battlefield if they were the first thing in the line of fire.  This presented some implementation (and trolling) issues, but might be fun if we have time and complexity to spare.

# Poison

- **Apply Basic Poison**
  - Cost: 1 AP 
  - Effect: Self-Buff; Uses 1x *basic poison*. attacks for rest of the battle deal 20% base weapon damage as poison damage.  Removed if another poison is applied.  Poison rating of 10 + Cunning/4.

# Idea in progress (do not delete)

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
