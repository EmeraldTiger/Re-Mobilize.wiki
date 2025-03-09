# New properties
## message2
Lets you specify a custom message when a key was used to open the door.

## pain_target
Target(s) to fire a target when NOT having the required key.

## dmg_take
Changes which conditions are met for the door to inflict damage to the player, depending of its value:
* 0: The door damages only when blocked (normal default behavior).
* 1: The door inflicts damage simply by being touched, even if not blocked.
* 2: Damaging when blocked and also if touched while in motion, but harmless when the door is still. Useful for moving obstacles like spikes.
