# New properties
## pain_target
Target(s) to fire when the looking/los check fails.

# New spawnflags
## Line of sight
When this spawnflag is checked, trigger_look changes its usual behavior and doesn't care anymore about the player looking at the trigger's target.
Instead, it simply checks whether a clear line of sight exists between the player and target, no matter the distance and the player's looking/facing direction.

## Don't fire main target
No matter if trigger_look works in "classic" mode or "line of sight" mode, when the check is successful all the trigger_look's targets are fired.
This spawnflag keeps the main target (set by the `target` property) from being triggered: that target is used for the check only.

This setting makes you able to trigger a message when looking from distance at a door without automatically opening it as a consequence, for example.
