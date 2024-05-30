The new message2 property lets you specify a custom message when a key was used to trigger the door.
The new pain_target property allows to fire a target when NOT having the required key.

**Re:Mobilize 1.2 onward:**
func_door now supports the "dmg_take" field, changing what situations the door inflicts damage to the player. When dmg_take = 0, the door damages only when blocked, as per normal behavior. If dmg_take = 1, the door damages just by being touched, even if not blocked. dmg_take = 2 is somewhere in between, damaging when blocked and also if touched while in motion, while being harmless when the door is still. Useful for moving obstacles like spikes.
