func_trains now support "synctarget" and "mangles" fields, as well as the "invisible" spawnflag.

Invisible (16) does exactly what it says and makes it so the func_train cannot be seen (recommend to combine with spawnflags 8: nonsolid). Invisible trains are intended to be used with the new "synctarget" feature, in which func_trains will cast out a trace in the direction of their mangles key, and any entity hit whose targetname matches the func_train's synctarget field will be triggered.

Synctargets let you create setups in which entities react to moving entities dynamically, avoiding the necessity of adjusting delays/waits manually.