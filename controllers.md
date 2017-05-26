# Difficulty Controllers
The list of enabled difficulty controllers contribute difficulty points to a mob (see: [spawning and difficulty](spawning)).  Each controller will contribute some amount of difficulty to the mob, and this can vary wildly.

# Controllers
## Achievement Controller
The achievement controller adds difficulty depending on which achievements players have received.  By default, all achievement values are zero, and progressive difficulty will attempt to generate a list of all the possible achievements, so that configuration is simple.  Uses the [MultiplePlayerCombinationType](MultiplePlayerCombinationType ) options for players close by.

It is suggested that care is taken to only add difficulty to achievements that merit it.  Taking Inventory, for example, means very little, but killing a wither (and unlocking beacons) could merit a jump in difficulty.

## Additional Players Controller
Adds difficulty for every extra player within 128 blocks of the mob to be spawned.  This makes working with more players more dangerous, to account for the extra damage output of each extra player.

## All Mobs Killed Controller
Adds difficulty for mob kills, regardless of which type of mob was killed or to be spawned (see "Specific Mob Kills Controller").  This slowly builds difficulty as mobs are killed.  Note that only player-caused kills are counted (not drops, lava, etc). Uses the [MultiplePlayerCombinationType](MultiplePlayerCombinationType ) options for players close by.

The configuration "PerHundredKillsAddedDifficulty" does not have to be an integer, and should probably be relatively low, or players may find themselves attacked by high difficulty mobs too early.

## Blocks Broken Controller
## Depth Controller
## Distance from Spawn Controller
## Player Time In World Controller
## Specific Mob Kills Controller