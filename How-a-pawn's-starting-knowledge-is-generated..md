The game will generate a pawn's expertise when it is first spawned following these rules. Two lists are generated: one of _technologies_ and another one for _weapon proficiencies_.

> _Human Resources_ generates a number of things based on data collected automatically from all available research projects and weapons, so every modded content is taken into consideration. This process is far from perfect though, and there might be inconsistencies and even errors with content that strays too far from vanilla standards. If you notice anything that could be improved, please let us know. The complete record for this data collection (at startup) and use (during the game) can be found in your game log, with entries marked with [HumanResources]. Turn on "verbose logging" for advanced details.

### Technology expertise
First, all technologies are classified according to their affinity with the basic skills ~~based on what kinds of things they unlock and what their descr~~ **using magic**.

Primarily, the technologies a pawn gets are based on his faction's tech level. If the pawn is a player's colonist, the pool of technologies for this process might also include the faction's starting technologies, those added on the scenario or even ignore the faction tech level entirely, depending on the chosen settings. There's also an option to guess a pawn's tech level based on their background stories. Whatever options you set up for the pool composition, this only affects the set of techs the **player's pawns** can draw from. NPCs will always draw from their backstories.

The base number of techs a pawn knows when he is created is:
* Neolithic and Medieval: 3
* Industrial: 2
* Spacer or higher: 1

When drafting from the background info, the number os techs is determined from their adulthood presumed tech level, and one slot (the second) is filled with a technology from their childhood. If the pawn is under age, only the childhood story matters, of course. If for whatever reason a tech level can't be determined from the pawn's backstory, the game uses their faction's. If that is also undefined, it falls back to Industrial.

If their highest skill is intelectual and at least level 7, there is a chance it gets assigned one tech that's one level higher than its own (on the first slot).

That number is further modified by the following factors:
* if the pawn's age is past half his life expectancy, +1
* if the pawn is not an adult, according to the game's classification, -1 up to -3 (for babies)
* if his highest skill is shooting or melee, -1 (because he gets extra weapons)

Then, these slots are filled according to the pawn's skills: 
1. A technology related to his highest skill.
2. A technology related to his second-highest skill or, if using the backstory, the skill most developed during childhood,
3. From there, random technologies from the selected pool until all slots are filled.

In case of a tie between skill levels, the passion levels break it.

There's usually no techs related to the _Animal_ and _Social_ skills, so pawns specialized on those get random technologies instead.

### Weapon proficiency
The weapons list is a much more straightforward process. Pawns get:
1. **All the common weapons**, things like beer, elephant tusks and wood logs;
2. **All basic weapons**, any weapon that isn't locked behind some technology but is at least at the same tech level as the pawn's faction (with some exceptions, mostly Royalty and other modded weapons that were patched in);
3. **Weapons he knows how to craft**, according to his tech expertise;
4. If their highest skill is _Shooting_ or _Melee_, **all ranged or melee weapons** from their tech level, respectively (or, for the player's colonists and according to the chosen settings, all weapons included in the scenario);
5. If he is a player's colonist and this setting is selected, **all weapons included in the scenario** (not default).
6. If he spawns already equipped with a weapon, that one.