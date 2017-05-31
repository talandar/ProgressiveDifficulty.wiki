# Defaults
When possible the defaults for controllers are based on what mods are installed.  For example, the Achievement controller will, if it finds no configuration, will attempt to discover all achievements that are registered, and set their value to 0.  In this way, you don't have to go and find registry names for achievements or mobs to set their difficulty.

# Relative Values
In almost all cases, the difficulty values used in this mod are entirely relative to each other.  The only time this is different is when using negative modifiers to prevent the spawn of mobs with "MobBaseDifficulty".  Negative values here are a chance of not spawning, so are localized from -100 to 0.  Any smaller values will prevent spawning just as well as -100 would if no other modifiers were present.