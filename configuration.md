# Regional Config
Starting with version 2, Progressive Difficulty's configuration deals in regions.  A Region is a defined box on the map that has a configuration.  Depending on what you want out of Progressive Difficulty, you may not need the entire region system.

## I want uniform difficulty in my entire world.
In This case, simply changing the settings in 

    `config/progressivedifficulty/progressivedifficulty.cfg`

    `config/progressivedifficulty/default/region.cfg`

    `config/progressivedifficulty/default/default.cfg`

allows you to control all the behavior you need.  You don't need to add any new regions for these settings to apply to all mobs in every dimension.

## I want some mobs to be configured differently than others.
In this case, in addition to the files above, you can create new files, such as

    `config/progressivedifficulty/default/Zombie.cfg`

    `config/progressivedifficulty/default/Creeper.cfg`

and change the control_ and mod_ sections to suit your desires.  This allows, for example, extra health on zombies to be very cheap, but more expensive on creepers, or make creepers more affected by the blocks broken controller.  The name to use for these files is the mob's registry name, which you can find examples of in any of the region.cfg files (MobBaseDifficulty produces a list of these by default).

## I want different areas of my world to follow different rules.
In this case, you'll want to create a new region alongside the default region.  This takes the form of a folder under 'config/progressivedifficulty/'.  For example:

    `config/progressivedifficulty/town/region.cfg`

    `config/progressivedifficulty/town/default.cfg`

    `config/progressivedifficulty/town/Creeper.cfg`

  This folder has all the same files and configuration as the default folder, plus, the region.cfg file has seven more properties - minimum and maximum X, Y and Z values, and a dimension id.  These configuration properties define the area in which the config of this region takes precedence over other regions.  If two regions overlap, the smaller region is used in preference.  This allows for, for example, the dungeon of the castle to have different configuration to the town the castle is in, even if the dungeon is entirely within the town's borders.

***

# Tips
* When building up a configuration, be sure to use the '/progdiff sync' command to sync the difficulty configuration that is loaded to what is configured.  With this command, you don't have to restart your client to reload any changed configurations.

# Notes
## Defaults
When possible the defaults for controllers are based on what mods are installed.  For example, the MobBaseDifficulty configuration will, if it finds no existing configuration, attempt to discover all mobs that are registered, and set their value to 0.  In this way, you don't have to go and find registry names for mobs to set their difficulty.  Similarly, the HQM and BetterQuesting controllers only appear if the needed mod is installed.

## Relative Values
In almost all cases, the difficulty values used in this mod are entirely relative to each other.  The only time this is different is when using negative modifiers to prevent the spawn of mobs with "MobBaseDifficulty".  Negative values here are a chance of not spawning, so are localized from -100 to 0.  Any smaller values will prevent spawning just as well as -100 would if no other modifiers were present.

## Debugging
You can use the /progdiff simulate[Detailed] [mobname] command to simulate spawns to see how difficult they would be.  Additionally, you can set B:debugSpawnDetails to true to log details for every mob spawned.  Additionally, this prints warnings for any controller that is misbehaving.

