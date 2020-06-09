The player controls the monster and can perform a wide range of different [actions](./Actions), i.e. [de-slime](./De-slime) territory with them. Each monster has a home (or favorite region/element) where it can recover from all the action. Monsters can be [breed](./Breeding). Asking the question, how the monsters differ from each other, leads to the different stats, which have influence on different game elements. Wie did have a [list of ideas](./Inspiration) for a lot more different stats, but decided to start implementing a game with the basic features.

**This page**:  
[Properties/Stats](#Properties)  
[List of monsters](#List-of-all-monsters) 

### Properties/Stats
* type - each monster is of some specific type (similar to biology). Monsters of the same type only differ in their stat-tree, but they start with the same set of (remaining) stats.
*Fluff-Stat like size or birthday ...
* HP - a maximum value (_e.g. Vitality/Vitalität_), as well as modification/scale (_e.g. ?_). Says how often a monster can be hit by slime, before it gives up and escapes this horrible world. 
* Energy - a maximum value (_e.g. Stamina/Ausdauer_), as well as modification/scale (_e.g. regeneration/Regenerationsfähigkeit_). All actions cost a specific amount of energy. At some point, the monster just needs to rest in order to refill its energy, because it's too tired for everything else.
* Action Points - a maximum value, as well as modification/scale (_e.g. fastness/Schnelligkeit_). One day - or one round - has only 24 hours - or, in this case, a limited amount of action points. 
* Experience Points (XP) - a maximum value, as well as modification/scale (_e.g. intelligence_). These points influence, how fast an when the monster can level its [skill-tree](./Skill-Tree).
* Happiness: a maximum value, as well as modification/scale (_e.g. Elementsbezug/element affinity_). Says, how good a monster is feeling. A monster needs to feel good to be able to _[de-slime](./De-slime)_, for instance. This stat is affected by the surrounding and the _element_ of the monster. 
* Element: Each monster has a favorite element, which makes it happy. There is a scale of element points between 0 and 5, which effectively modifies the _Happiness_-gain of a monster.
* Scaling/Modification Stat for _[de-sliming](./De-Slime)_ ability. Some monsters might be better/faster in that action.
* Scaling/Modification Stat for _[farming](./ressources)_. Some monsters might gain new resources easier or faster. 

All Stats of a monster can be derived from three values, defined as "Body", "Mind" and "Soul" (see also [body-mind-soul](./BodyMindSoul)).

### List of all monsters

* Strolchholz
* Apfelmon
* Reh
* Toasterhund

### Still open for discussion:

* Where is the difference between Scaling for regeneration and scaling for energy? Isn't regeneration covered by a combination of scaling for energy and scaling for HP?





-------------------
* Level: how does a monster gain a level? Which characteristics are changed if a monster gains a level? Can the player influence these changes? with each new level, the monster gets a skill point that can be assigned to any reachable skill in the skill tree.
* Luck?
* Attack?
* Defense?
How does the surrounding affect the monster in detail?