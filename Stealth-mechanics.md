# Overview

Stealth may be used inside or out of combat.  Out of combat, it may be used to avoid monsters or to enter combat with monsters from a closer distance and without having to spend AP on Stealth.  In combat, Stealth can be used to avoid monster detection (and targeting), gain a small chance to avoid attacks via miss chance, and use special abilities requiring stealth.  

# Mechanics

## Out of combat Stealth

If you can see a monster, it can see, hear, or smell you.  As soon as you can see a monster on the map, every time you move or perform certain "noisy" actions, it has a chance to detect you.  Once a monster is aware of you, you will need to leave the room you are in and re-enter (in stealth) to again avoid detection.  The chance to be detected is based on your [[Cunning]] attribute, and stealth modifiers granted by your equipment, buffing potions/spells, and the monster's [[awareness]].  How noisy your activity is and whether the monster is considered [Infamous](https://github.com/basepi/akintu/wiki/Infamous-Monsters) or a [[Boss]] monster will also impact it.

There is a minimum chance of being detected, no matter how sneaky you are (unless aided by powerful magic) of 0.5% per activity.

- Chance of detection = (Base 15%) - ([[Cunning]] - 10) - (Stealth modifiers) + (Monster Awareness) + ([[Noise]]) + (15 if infamous OR 10*Monster Level if Boss)      

### Examples

- Oblivious Monster: Awareness = 5
- Cunning Thief: Cunning = 25
- Dark Clothing: Stealth + 5
- Just walking: Noise = 0
- Total = 15% - (25 - 10) - (5) + (5) + 0 + 0 = 0.5% chance of detection per move.

***

- Same situation but picking a noisy lock
- Moderately Noisy lock: Noise = 40
- Total = 40% chance of detection per attempt

***

- Higher Level example of a nearly worst case scenario...
- Level 13 Boss monster: Awareness = 40
- High Level Cunning Thief: Cunning = 45
- Magically Silent Clothing: Stealth + 15
- Extremely Noisy lock: Nose = 100
- Total = 15% - (45 - 10) - (15) + (40) + (100) + (10*13) = 235% chance of detection per move (100%) 

Thus it is nearly impossible to sneak past a high level boss, but it is doable.  The trick is to stack +Cunning gear, +Stealth gear and skills, Stealth Potions, Invisibility Spells, Silence Spells, and unlock that lock on your first try.

### In combat Stealth

The stealth mechanics are very similar to out of combat stealth except your chance of detection is not affected by noise.  Also, you can re-stealth later in combat and hide from the monster once more should you be detected.  Finally, the chance of detection is just rolled once per turn per monster.

- Chance of detection = (Base 15%) - ([[Cunning]] - 10) - (Stealth modifiers) + (Monster Awareness) + (5 if infamous OR 2*Monster Level if Boss)    

- Just borrowing the third example...
- Level 13 Boss monster: Awareness = 40
- High Level Cunning Thief: Cunning = 45
- Magically Silent Clothing: Stealth + 15
- Total = 15% - (45 - 10) - (15) + (40) + (10*2) = 25% chance of detection per turn

Much easier in combat...

## Replacement Abilities

Ninja and Shadows have special abilities that replace Stealth.  

### Conceal
Ninjas gain *Conceal* which performs the same out of combat but in combat does not hide the character from monsters.  Instead it gives a larger chance for enemies to miss the ninja outright (35% instead of 15%.)  Furthermore, Ninja attacks break Conceal only 50% of the time (instead of 100%.)

### Shadow Walk
Shadows learn *Shadow Walk* which is an enhanced version of stealth that is harder to detect both in and out of combat.  Also, unlike Stealth, it does not have a cooldown and costs 1 less AP.  Shadow Walk gains double the benefit from Cunning when determining detection.

# Monster Stealth

Monsters that can stealth or turn invisible are treated the same on the overworld as a normal hidden object except that it can engage in combat with you whether you detect it or not. Also you roll to detect the monster every time it moves, not when you do. Inside battle, you make the same awareness roll vs. their difficulty rating but only once per turn. (See: [[Awareness]] for exact details)