Each monster has a skill tree. In the beginning there are only a few skills visible in the skill tree, which are [passed on](./inheritance) by the parents or individual special skills. The general concept is based on two main points:
* the tree is _dynamic_, meaning that for each monster individually the skill tree changes during the game, depending on different experiences, like events. As we link skills to what each monster experiences and lives through, we do not actually have a tree-structure in form of levels anymore, although not all skills are equally good...
* Skills have _two stages_: They first need to be found, which one could compare to the monster _having the idea_ of doing or trying something. Those skills can then be learned by the monster gaining experience points until they are _"mastered"_ and with that usable by the monster without failures or errors.
In addition several other components influence the strength of possible skills, like the element affinity of a monster resulting in slightly stronger attacks. Skill cannot be lost again.

This system has several issues:
1. _We need to give enough trigger moments in which a monster can find a new skill._ 
Considering this, during the gameplay will not only occasionally happen (sudden) events, but also every time something happens, for instance a neighboring monster gets hurt, the chosen monster finds out about an appropriate skill, like "healing". 
2. _It's not easy for the player to keep an overview of possible skills._ To partly counter that the user will be able to see those hexagons specially marked, on which the selected monster would be able to find a new skill (in form of a triggering event). This solution does not cover the passive skill finding, like "healing" (compare example above).
3. _Master different proficiencies of a skill, let's say "flaming sword 1" and "flaming sword 2"._ Without a level structure we have to find a different way, so we solve this via seperated skills, but as a condition for learning "flaming sword 2" the monster must have mastered "flaming sword 1". Skills can also have additional conditions linked to minimum [body-mind-soul](./Body-Mind-Soul) values, the monster must have to actually learn a specific skill. This last point is for instance important to rise the costs  for "stronger" or "better" skills.   

Possible [skills](./Skill-Template) in the skill tree
* attacks
* buffs and debuffs
* terraforming
* de-sliming 
* passive skills: better properties of the monster
* others
Keep in mind: Every monster can already perform every action in the simplest way. So learned skills add some more possible action or buffs.

Open questions:
---
* How is the building "school" influenced by this?
* How do we integrate the "finding skill" event/trigger in the UI?
* Do we want/need to solve the overview-problem any further? If so, how?
* How many power-levels do exist and how is determined which skill is better/more powerful than another?   