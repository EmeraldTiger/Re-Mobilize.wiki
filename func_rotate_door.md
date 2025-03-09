# Targets
func_rotate_door is now able to trigger its targets at the end of the rotation.

The `target` property being already used to target a rotate_object with no associated behavior, the real useful targets to use are `target2` to `target4` and `killtarget`/`killtarget2`.

# New properties
## noise4
Custom door closing noise (identical to opening noise if not set).