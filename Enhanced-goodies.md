# Spawn then drop

This new spawnflag is an alternative to progs_dump 3.0's 'Trigger spawned' spawnflag and is intended for goodies spawning mid-air. It works fundamentally the same as 'Trigger spawned' except that the pickup spawns mid-air then drops down to the floor (in progs_dump 3.0 an item can either spawn directly at floor level or spawn-and-stay mid-air). You can adjust the time it takes for the goodie to fall down thanks to the 'delay' property (default 0.2).

# Triggered respawn

In progs_dump 3.0, goodies can be triggered to spawn on activation only. After that first activation, they either adopt the vanilla Quake behavior or (if .ritem is set to 1) respawn regularly afterwards according to a timer (with a possible respawn count limit).

Re:Mobilize brings an additional option for more control: if .ritem is set to 2, the same goodie can be triggered to spawn as many times as you like. Like before, a goodie can be respawned only if grabbed previously; you cannot spawn instances again and again, only one by one. But unlike the .ritem|1 way, this is not anymore a hybrid "decide only once, then automatic timer" situation but a fully managed "decide each time" situation.

A typical use case for this feature is when shooting is required, like the player is trapped in a room where the only way out is a door triggered by a shootable button. To avoid a soft lock, it's necessary to check the player's ammo inventory thanks to trigger_filter and, if empty, spawn shells... And do it as many times as necessary to avoid a situation where the player would pick up the shells, shoot at random targets and waste their supplies, before eventually spotting the shoot button when having run out of ammo again... while still being able to stop the respawn as soon as the door was open, to avoid a never ending source of ammunition.