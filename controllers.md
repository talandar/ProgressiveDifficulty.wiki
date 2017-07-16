# Difficulty Controllers
The list of enabled difficulty controllers contribute difficulty points to a mob (see: [spawning and difficulty](spawning)).  Each controller will contribute some amount of difficulty to the mob, and this can vary wildly.

# Controllers
## Additional Players Controller
Adds difficulty for every extra player within 128 blocks of the mob to be spawned.  This makes working with more players more dangerous, to account for the extra damage output of each extra player.

## All Mobs Killed Controller
Adds difficulty for mob kills, regardless of which type of mob was killed or to be spawned (see "Specific Mob Kills Controller").  This slowly builds difficulty as mobs are killed.  Note that only player-caused kills are counted (not drops, lava, etc). Uses the [MultiplePlayerCombinationType](MultiplePlayerCombinationType ) options for players close by.

The configuration "PerHundredKillsAddedDifficulty" does not have to be an integer, and should probably be relatively low, or players may find themselves attacked by high difficulty mobs too early.

## Blocks Broken Controller
Adds difficulty for each block broken.  This would have the effect of gradually raising the difficulty over time, while the player mines or harvests.  This value should probably be small, to avoid a heavy branch-miner (or instant-mine miner) from being overwhelmed by very difficulty mobs.  Uses the [MultiplePlayerCombinationType](MultiplePlayerCombinationType ) options for players close by.
## Depth Controller
Adds difficulty depending on the depth of the spawn.  Spawns at or above Y=64 are not affected.  Each block of depth below Y=64 adds the configured difficulty.  This means mobs spawning in low caves or branch mines at diamond level are more difficult.
## Distance from Spawn Controller
Adds difficulty depending on the distance from spawn.  This is calculated as straight-line distance from the spawn point, sqrt(X^2+Z^2).  Though the configuration is is described as being per hundred blocks, it is added gradually, not at 100-block intervals.
## Player Time In World Controller
Increases difficulty over time while the player is in the world.  Adds Difficulty per the length of a minecraft day (20 minutes), but skipping the night does not increase the counter.  (The counter tracks time played, not minecraft days.)
## Specific Mob Kills Controller
Similar to the All Mob Kills Controller, adds difficulty based on the number of mobs killed, but of the specific type to spawn.  Killing more creepers gradually makes creepers more difficult.  For technical reasons, mobs without a spawn egg do not get tracked.  Checking the stats screen while in game should show a list of mobs that this controller works for.
## Achievement Controller (Minecraft 1.11 only)
The achievement controller adds difficulty depending on which achievements players have received.  By default, all achievement values are zero, and progressive difficulty will attempt to generate a list of all the possible achievements, so that configuration is simple.  Uses the [MultiplePlayerCombinationType](MultiplePlayerCombinationType ) options for players close by.

It is suggested that care is taken to only add difficulty to achievements that merit it.  Taking Inventory, for example, means very little, but killing a wither (and unlocking beacons) could merit a jump in difficulty.
## Advancement Controller (Minecraft 1.12 only)
As with the Advancement Controller, uses which advancements the player has achieved to add difficulty. Uses the [MultiplePlayerCombinationType](MultiplePlayerCombinationType ) options for players close by.

## HQM Controller (Minecraft 1.11 only, requires HQM installed)
The HQM Controller adds difficulty based on a 'reputation' score inside HQM.  This controller is only enabled if HQM is also in the pack.  Quest makers can use HQM to add or remove difficulty per player by adjusting a reputation score to suit them.

## From Spawner Controller (Minecraft 1.12 only)
Adds difficulty depending on if a spawn is from a mob spawner.