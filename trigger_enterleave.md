This trigger fires its targets in 2 occasions: when the player comes into contact, and when they leave contact.
Contrary to regular triggers going on firing their targets as long as the player stays in the trigger volume, here only entering or leaving the trigger volume matters. The player can stay any time inside the trigger or touching it, nothing more will happen until they leave.

Upon entering, the targets taken into account are those referenced in the trigger's target, target2 and/or killtarget properties.

Upon leaving, the targets taken into account are those referenced in the trigger's target3, target4 and/or killtarget2 properties.