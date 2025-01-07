func_togglewall now supports the `.target`, `.target2`, `.target3` and `.target4` properties.

# Toggling
Any entity targeted by any of these properties is toggled accordingly to the func_togglewall itself. If set, the 'Start off' spawnflag also applies to it.

func_togglewall can therefore be turned into a master entity controlling the appearance of a whole pack of entities (point or brush entities): misc_model, button, door, etc. are thus able to pop from nowhere, suddenly disappear, or be replaced by slightly different variants, all that mid-game.

If you put 2 togglable entities in the same place, one initially on and the other initially off (by means of their controlling func_togglewall's spawnflags), from the player's perspective they swap.
For example a plain wall turns into a door. Or a retriggerable button is replaced by an identical one, except it's wait|-1.

# Regular door special case
A regular door will mess up as a surrounding trigger is automatically created around it at spawn time by the game (that's what allows its opening upon approach). The automatic trigger isn't targeted by func_togglewall, so it goes on functioning even when the door model is toggled off, and may recall the model prematurely.
To work around this situation, give your door a targetname and create manually the trigger around it. If you want to mimick the exact same setup as for regular doors, the trigger should extend by 60 units from the surface of the door's box on the x and y dimensions, and by 8 units above and below. Then make func_togglewall target the door's model AND trigger.

# Entities teleportation

Unlike func_togglevisiblewall which works by toggling an entity which stays in place, func_togglewall's way of toggling revolves on instantly transporting the entity ver far away, off the map boundaries. It's nothing more than how teleporter work. So thanks to the Re:Mobilize version of func_togglewall, you're basically able to teleport any kind of entity, not just players or monsters: buttons, doors, etc.

No matter is they're in place or away, all the entities targeted by func_togglewall remain fully functional. It 


Both buttons are fully functional. It works with any kind of entity: point or brush (misc_model, func_wall, door, etc.) with just a small caveat about normal doors (see wiki page).

The func_togglewalls themselves can be put anywhere, they act more like triggers in this context. Yet they're blockers so out of the player's way is better.