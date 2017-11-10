# 3.1
* Fix a couple crashes when a mob doesn't register a mob egg for a mob, or the mod is disabled through B:DifficultyControlEnabled=false
* Improved logging and resilience to misbehaving controllers.

# 3.0
* new console commands "simulate" and "simulateDetailed" that displays the difficulty of a mob that spawned at your location.  Takes a mob as a parameter for things like the specific mobs killed controller.  The detailed version prints a chart explaining the contribution from each controller as well.
* better black-listing of non-aggressive mobs.  See the new IMob filter.  This means that by default, non-aggressive mobs will not be modified in any way, including blocking them from spawning. (fix #3)
* Stop skeletons from rarely spawning without being modified - this would occur when they would have been a spider-riding skeleton.  The spider-riding code ignored the usual spawn mechanics, and so skipped being modified.
* Note for anyone using the API: removed the CheckSpawn event from SpawnEventDetails, as it didn't have a lot of value that wasn't captured otherwise.  If this hurts an add-on or the like, please let me know.  This is why Progressive Difficulty is now 3.0, as the API changed.
* **I'm dropping 1.11 support with version 3.0**.
# 2.0.1
* Fix very spammy log messages about which region an entity was in.  
* Added entity region info to the configurable debug log.
# 2.0
* Area, dimension, and Mob based configs.  Allows regions in the world to have different difficulty settings, and allows each mob to have their own settings within that region.  Allows significantly finer control over the difficulty of the world.
* A defined API for other mods to add Controllers or Modifiers that won't break.
* new command "progdiff region" that tells the player what region they are in
* (1.11) Piercing modifier for the 1.11.2 version.
* (1.11) BetterQuesting Mod integration - difficulty is a possible reward when both mods are installed.  This lets pack makers add or subtract difficulty as needed when quests are completed.
# 1.3.1
* fix potential crash with mobs that lack a "damage" attribute.
* better logging (and no more crashing) when a controller or modifier misbehaves
# 1.3
* (1.12) Advancement Controller
* Change "Strength Modifier" to "Add Damage Modifier". Directly edits damage done, instead of adding the strength potion effect. This makes it work for all non-arrow-shooting mobs. This means creepers, guardians, and a few others now do extra damage with the modifier that didn't before.
* New command (/progdiff advancements) that prints a list of advancements for use in configuring the Advancement Controller
* New command (/progdiff killmobs) that kills ALL mobs. including farm animals, etc.
* New On Hit modifiers that apply potion effects when you are hit by the mob (including from arrows, creeper explosions, etc). Slow, Mining Fatigue, Blind, Hunger, Weakness, Poison, and Wither effects are included.
* (1.11) Integration with Hardcore Questing Mod. Uses a reputation as a difficulty counter. This should let HQM pack makers easily configure the difficulty as the player progresses.
# 1.2
* new console command to kill modified mobs
* configurable caps for controllers that could scale endlessly
* (1.12) piercing modifier - ignore player armor
* (1.12) from spawner control - add difficulty to spawner spawns
* Initial 1.11.2 release
* (1.11) Achievement Control - add difficulty based on completion of achievements
# 1.1
### New Modifiers
* Gaze Modifiers:  Debuff the player with an effect while a mob with this modifier is targeting the player, and the mob can see the player.
** Slowness
** Mining Fatigue
** Hunger
** Weakness
* Vampiric Modifier:  Returns a fraction of damage done as health to the mob
* Fire Aspect Modifier:  Sets the player on fire on hit
* Regeneration Modifier:  Mobs regain health over time

# 1.0
Initial Release!



