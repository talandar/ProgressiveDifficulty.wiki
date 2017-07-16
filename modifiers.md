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
### Add Damage Modifier
The mob attacks do increased damage.  Not applicable for skeletons (or other mobs that register as 'ranged').
## Gaze Modifiers
These modifiers apply a standard Minecraft potion effect to the player when the mob with the modifier is targeting the player, and can see the player.  This covers several modifiers:  Slowness, Mining Fatigue, Hunger, and Weakness.
## On Hit Modifiers
These modifiers apply a standard Minecraft potion effect to the player when the mob hits the player.  This covers several modifiers:  Slowness, Mining Fatigue, Blindness, Hunger, and Weakness, Poison, and Withering.
## Piercing Modifier (Minecraft 1.12 only)
Damage done by a mob with this modifier ignores armor entirely.