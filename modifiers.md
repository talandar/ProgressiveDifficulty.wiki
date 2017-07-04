# Modifiers
Modifiers are used during the [spawning](spawning) of mobs to add difficulty to those mobs.  Each modifier is configurable and disable-able.
## Add Health Modifier
Adds a point of health (half a heart) to a mob per time it is chosen.  Valid for all mobs.
## Regeneration Modifier
Regenerate health over time, as the potion effect.  Valid for non-undead mobs (creepers, endermen, etc)
## Fire Aspect Modifier
Set the player on fire for three seconds on hit.  Valid for all mobs.
## Vampiric Modifier
Return some fraction of damage dealt to the player as health to the mob.  Uses pre-armor damage for health regain.  Valid for all mobs.
## Creeper Precharge Modifier
Causes a creeper with this modifier to spawn charged, as if it had been hit by lightning.  Not valid for non-creepers.
## Potion Modifiers
These modifiers apply a standard Minecraft potion effect to the mob
### Resistance Modifier
Applies resistance to the mob.  Each point of resistance is a 20% damage reduction, and 5 points of resistance causes the mob to be mostly immune to damage.  Valid for all mobs.
### Speed Modifier
The mob increases in walk speed. Valid for all mobs.
### Strength Modifier
The mobs melee attacks are improved as with the strength potion effect.  Not valid for ranged mobs.
## Gaze Modifiers
These modifiers apply a standard Minecraft potion effect to the player when the mob with the modifier is targeting the player, and can see the player.
### Slowness
Slow the player's movement.
### Mining Fatigue
Slow or prevent the player's mining.
### Hunger
Deplete the player's hunger bar.
### Weakness
The player does less damage.
## Piercing Modifier (Minecraft 1.12 only)
Damage done by a mob with this modifier ignores armor entirely.