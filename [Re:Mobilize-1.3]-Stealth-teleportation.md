# Description
If a trigger_teleport targets a func_illusionary instead of a point entity as usual, then the teleportation automatically occurs in stealth mode, ignoring most of the usual teleportaion shennanigans:
* no particle fog at origin or destination
* no change in the player's facing angle & velocity

The intended use case is for teleporting the player from a starting room to a carbon copy destination room looking exactly the same, without realizing.

⚠ Caveats:
* The usual humming sound of the teleporter is not automatically deactived (because it's not part of the teleportation process, strictly speaking). So you need to explicitly check the 'Silent' spawnflag.
* The func_illusionary must be targeted using its `.targetname`. `.targetname2` to `.targetname4` are not supported.

# Func_illusionary requirements
For the illusion to be convincing, not only the starting and destination rooms must be identical, but the func_illusionary must occupy the exact same space at the remote location (same place and dimensions as the trigger_teleport in the starting room).

The player will thus leave/enter at the same place before/after relatively to the teleporter and func_illusionary.

# Telefragging
Telefragging still occurs for mere safety reasons, but if anything would be telefragged the illusion would vanish, so better make sure the destination area is clear.

# About monsters and pickups
Only the player is teleported, so beware of any non-static entity which might be in the player's field of vision at the moment they teleport: it would suddenly pop out of nowhere or inexplicably vanish and break the illusion.

It is especially problematic with monsters, projectiles or particles whose moves can't be controlled. So better be sure no stealth teleportation might occur in a place where such things can be.

Also pay attention at pickups: if the player grabs one in one of the rooms, it should not show up anymore in the other one (see sample map below).

# Sample setup

![image](https://github.com/user-attachments/assets/4f770fb7-da92-482e-8be6-1f2735e6ed99)

This is the test map used to check the feature. There are two identical rooms side-by-side (in-between separation wall hidden for the clarity of the screenshot) at the exception of a written mural telling the player in which room they are (that's for testing, in real life any clue the place has changed would be wiped of course!).

There are two teleporters: one forward to the "after" room, the other backward to the initial room. Each targets a func_illusionary. It acts as a passive target and won't show up in game no matter its texture in the editor. Its main characteritics consists in occupying the exact same place & volume relatively as the trigger_teleport which targets it.

The explobox and light are there to give small bits of character to the room but are not part of the teleportation system, of course. Yet, as a nice touch, if any of the exploboxes is destoyed its counterpart is killtargeted, thus ensuring the illusion is maintained.