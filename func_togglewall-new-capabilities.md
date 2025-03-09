# func_togglewall
func_togglewall is a somewhat overlooked entity by Hipnotic providing an invisible wall that can be toggled on and off. Not only it sounds pretty specific and reserved for niche use cases, but it offers almost no customization options (compared to the more evolved func_togglevisiblewall).

Last but not least: its implementation is hacky!

Indeed, instead of actually "toggling", what it really does is teleporting itself out of the maps boundaries by applying a huge offset to its origin (by 8000 units in each coordinate).

The new capabilities brought by Re:Mobilize take advantage of this hacky implementation to push things even farther on the hacky way!

# Group toggling
func_togglewall now supports the `.target`, `.target2`, `.target3` and `.target4` properties.

Any entity targeted by any of these properties is also toggled (actually moved, cf. above) accordingly to the func_togglewall itself. If set, the func_togglewall 'Start off' spawnflag also applies to its targeted entities, which means they start off map.

func_togglewall can therefore be turned into a master entity controlling the appearance of a whole pack of entities (point or brush entities). 

misc_model, button, door, etc. are thus able to pop from nowhere, suddenly disappear, or be replaced by slightly different variants, all that mid-game.

In such a context, func_togglewall is likely not used for the toggling capability of its OWN model, but acts more like a fancy kind of trigger. So you can put it anywhere (it's invisible anyway), just don't forget it's a solid blocker, so better put it out of the player's way.

# Entity replacement
If you put 2 togglable entities in the same place, one initially on and the other initially off (by means of their controlling func_togglewall's spawnflags), from the player's perspective they swap.

For example a plain wall turns into a door. Or a retriggerable button is replaced by an identical one, except it's now wait|-1.

# ⚠ Messing up with moves
You should be careful when applying the toggling (which is actually a kind of moving) to an entity whose native capabilities already involve moving (button, door, train, plat…). Make sure that the toggling doesn't happen while the entity is moving. It may cause a weird undesired outcome.

# Entities teleportation
func_togglewall's way of toggling revolves on instantly transporting entities far away. It's nothing more than how a teleporter works. So, thanks to the Re:Mobilize version of func_togglewall, you're basically able to teleport any kind of entity, not just players or monsters: buttons, doors, etc.

As long as you don't interfere with a targeted entity's native behavior (cf. above) it remains fully functional (ex. a working door able to teleport from here to there).

By default the teleportation occurs between
* (origin) where the entity is placed in the map by the mapper
* (destination) a remote point located 8000 units away in each direction

The destination offset defaulting to '8000 8000 8000' can be customized thanks to the func_togglewall's `.view_ofs` property. If the customized offset is not as big as the default one, it may correspond to a destination which is still inside the map boundaries. Maybe even just a few units away. By chaining such close teleportations, you could make a goodie move away from the player as they get close, or whatever you have in mind.

# Regular door special case
Please note there's a small trick with regular doors (i.e. not shootable, actionable, triggered or requiring any key — would it be a custom one or not).

A regular door will mess up as a surrounding trigger is automatically created around it at spawn time by the game (that's what allows its opening upon approach). The automatic trigger isn't directly targeted by func_togglewall, so it remains in place when the toggling occurs and goes on functioning even when the door model is away. For that reason it may recall the model prematurely.
To work around this situation, give your door a targetname and create manually the trigger around it. If you want to mimick the exact same setup as for regular doors, the trigger should extend by 60 units from the surface of the door's box on the x and y dimensions, and by 8 units above and below. Then make func_togglewall target the door's model AND trigger.