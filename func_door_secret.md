# lip & speed
Mappers can now specify a speed and lip just like regular doors.

# noise3
If set to the special harcoded value "0", there is no stop sound and the door's move sound is neither interrupted halfway nor halfway back, and goes on playing all along.

# state
A new **state** property tracks the opening state of the door:

0. Closed (default)
1. Half way (when the first move has completed)
2. Open (when the second move has completed)
3. Half way back (when the door has returned half way during its closing sequence)

This allows to trigger events when the secret door is in a certain state thanks to trigger_filter.

# frame
If the door has an + texture on it (e.g. +0something like buttons), it switches to its altenate frame until the door has returned to initial state and can be opened again. The + texture then switches back to its initial frame (until it's wait -1, in which case the alternate frame stays forever).

# New spawnflags
## Staged targets
This spawnflag changes how func_door_secret handles its `target` to `target4` properties.

Normal case: all the targets are fired when the door starts opening.

If the 'Staged targets' spawnflag is checked:
* `target` is fired when the door starts opening.
* `target2` is fired when the door has finished opening.
* `target3` is fired when the door starts closing.
* `target4` is fired when the door has finished closing.