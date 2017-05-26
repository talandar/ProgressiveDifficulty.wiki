# Spawning

Progressive Difficulty works by modifying standard minecraft spawns as they are added to the world.  This happens in two steps.  First, a difficulty score is determined for the mob to be spawned, and second, a set of modifiers are found to adjust the mob to the correct difficulty.  In this way, each mob has an unpredictable set of additional modifiers, from extra health, to strength, to creepers coming precharged, adding to combat difficulty.
## Determining Difficulty Score
Each enabled [Difficulty Controller](controllers) is run for the mob to be spawned.  Each controller outputs a difficulty score, and the score across all the controllers are summed to create a total difficulty for the mob.
## Applying Difficulty Modifiers
Using the difficulty score from the controllers, a set of random [modifiers](modifiers) are picked, based on their weight, and applied to the mob.  This happens until the remaining difficulty is low enough to be ignored (a configurable value) or there are enough failures to apply a reasonable modifier (also configurable) that the engine gives up, and allows the mob to spawn with a slightly reduced set of modifiers.