func_togglewall now supports the `.target`, `.target2`, `.target3` and `.target4` properties.

Any entity targeted by any of these properties is toggled accordingly to the func_togglewall. If set, the 'Start off' spawnflag also applies to it.

func_togglewall can therefore be turned into a master entity controlling the appearance of a pack of entities: fully functional buttons, doors, etc. are thus able to pop from nowhere, suddenly disappear, or be replaced by slightly different variants, all that mid-game.

⚠ Caveat ⚠
A regular door will mess up as a surrounding trigger is automatically created around it at spawn time by the game (that's what allows its opening upon approach). The automatic trigger isn't targeted by func_togglewall, so it goes on functioning even when the door model is toggled off, and may recall the model prematurely.
To work around this situation, give your door a targetname and create manually the trigger around it. If you want to mimick the exact same setup as for regular doors, the trigger should extend by 60 units from the surface of the door's box on the x and y dimensions, and by 8 units above and below. Then make func_togglewall target the door's model AND trigger.