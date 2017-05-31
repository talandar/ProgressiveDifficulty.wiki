Common To several difficulty [controllers](controllers), the MultiplePlayerCombinationType is a per-controller configuration that determines how the individual difficulty of several players is condensed into a single score for a mob.  Each controller can be configured to combine the player difficulties in a different way, if desired.

For all the below, Players within a 128 block radius of the mob's spawning position are taken into account
* AVERAGE: average the player-determined difficulties for the mob.
* MIN: take the minimum difficulty as the chosen difficulty.
* MAX: take the maximum difficulty as the chosen difficulty.
* SUM: add all player-determined difficulties and use that for the mob.  Could get out of hand quite quickly, depending on how the controller is configured.
* CLOSEST: Use the player-determined difficulty of the closest player to the mob.  This basically ignores other players in the area.