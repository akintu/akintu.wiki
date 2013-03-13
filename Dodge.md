# Overview

Dodge is used to avoid physical attacks completely.  Accuracy attempts to negate dodge when attacking.

## Mechanics

Dodge and Accuracy follow a piecewise function that is hidden from the player (but revealed in a manual; they just shouldn't have to know it to play.)

### Accuracy >= Dodge
- If Accuracy = Dodge, chance to hit is 80%.
- Every point of accuracy greater than dodge increases this chance by 1% up to 100%.
- Every point of accuracy beyond that grants +0.25% critical chance.

### Accuracy < Dodge
- If dodge is greater than accuracy by 1 to 5 points, it contributes 4% reduction in chance down to 60%.
- If dodge is still greater, it then contributes -3% down to 30%.
- If dodge is still greater, it then contributes -2% down to 10%.
- If dodge is still greater, it then contributes -0.5% down to 5%.
- If dodge is still greater, it contributes -2% critical chance from that attack (assuming it hits.)

### Notice

The use of reduction on critical chance applies to player attacks against very dodgy monsters, not monster attacks vs. players because monsters can not deal physical critical hits.