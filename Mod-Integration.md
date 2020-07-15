Currently, Progressive Difficulty integrates with two mods, both of which become [difficulty controllers](controllers), providing changed difficulty when enabled.  These are only available in the 1.11 version for now.
# Hardcore Questing Mod
The HQM mod integration uses the HQM concept of 'Reputation' to define difficulty.  Quests can add and remove reputation to adjust difficulty.

Create a reputation within the HQM book as an editor, and have quests add or remove rep to it.  The name of that reputation is used in the configuration of the HQM controller to link the two up.

# Better Questing Mod
When both mods are enabled, a new "Reward" option is available when building an BQ Quest.  progressivedifficulty:difficulty rewards (positive or negative) difficulty points on a per-player basis.  This is all configured via the BQ quest configuration api.