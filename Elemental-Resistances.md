# Overview

Elemental resistances function based almost exclusively off of equipment and spells. (a small number of abilities affect them.)  These resistances provide a flat percentage of reduction from damage of that source.  Resistances are capped at 80% reduction for players, much like physical DR.  Resistances above 80% count as a buffer against rare abilities that lower or ignore a portion of elemental resistance.

## Elemental Vulnerability

Some abilities may give elemental vulnerability which acts as a negative resistance.  This is always applied ONLY if the target already has 0% elemental resistance against that element.  Otherwise it behaves as a reduction in elemental resistance.  This is usually clear in the spell/ability description.

Example:  Spell A lowers fire resistance by 20% OR causes a 20% fire vulnerability.  Monster X has 30% Fire resistance; his would be lowered to 10% after the spell.  Monster Y has 5% Fire resistance; his would be lowered to 0% but no lower after the spell.  Monster Z has 0% Fire resistance; he is given the fire vulnerability debuff so his effective resistance is now -20%. 

Not all spells that lower resistances also give a vulnerability.  A spell or ability must explicitly state that it can cause a vulnerability if it is to do so.

## Note: Poison Tolerance

Note that Poison Tolerance (see: [[Attributes]]) is not Poison Resistance.  Poison Resistance reduces poison damage by a set percentage.  Poison Tolerance is used to ignore the effects of many poison attacks entirely.  It is used more often against non-magical poison than magical poisons, which usually ignore tolerance.