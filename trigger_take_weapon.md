The vanilla behavior of this trigger in progs_dump 3.0 is described as such:
_Remove shotgun on touch. Place at info_player_start for an axe only spawn._
_Make sure and add a weapon_shotgun to your map!_

This is still possible, but you can now also remove one or several weapons of your choice (except for the axe) and/or control the player's ammo inventory.

The new Re:Mobilize behavior takes the precedence over the vanilla behavior if any of spawnflags, ammo_shells, ammo_nails, ammo_rockets or ammo_cells has a value > 0.
Once the job done, the trigger becomes inactive (it can be reactivated later thanks to target_setstate if needed).

**spawnflags** tells what weapon(s) to take from the player's inventory.

**style** tells what to do with the ammo fields having a value > 0 (values <= 0 are ignored): add/subtract the value relatively to the current inventory value or set the absolute inventory value.

If needed, the ammo values are cut off to always stay in the legal [0..100] range ([0..200] for nails).