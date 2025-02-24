# Quake vs Doom
For the sake of an intense fast action paced game where constant movement is key to survival, Quake removed the concept of "action key" which previously existed in Doom. Doom players had to hit an action key on their keyboard to open a door, trigger a switch, push a button… In Quake, things react directly to being touched (buttons) or even simply approached (doors).

This has downsides:
* Doors are susceptible to open prematurely to the player's liking, not letting them fully control their flow.
* Keys or puzzle items are automatically used, sometimes before the player can think of it or even realize; it can feel frustrating that puzzles autosolve themselves without your active participation, like if the game is smarter than you and doesn't even give you a chance to use your brains.

# Actionable entities in Re:Mobilize
Re:Mobilize re-enables the Doom way for the following entities:
* func_button
* func_elvtr_button
* func_door
* trigger_once
* trigger_multiple
* trigger_usekey

From Re:Mobilize ver 1.3, you can set the new `actionable` property to any non-zero value on these entities to make them actionable. An actionable entity behaves as normal, except it first requires the player to hit the action key to perform its duty.
The feature is defined on a per-entity basis and is totally optional. So you can turn all entities of the classnames above to actionable in your map, or only this or that classname, or only this or that specific entity, or no entity at all (default).

# Important notes about gameplay
* It is strongly advised that you set up a way to teach the player about the action key as it's no standard Quake gameplay. Actionable setpieces should be signposted so that the player knows what to do when they encounter one.
* For the action key to be taken into account by an actionable entity, the player must be touching it; the action key doesn't operate from distance. It is therefore harder to open an actionable door while keeping the player's momentum and speed during an intense fight; actionable doors may make the action more intense and risky for that reason… or safer if the door hides monster reinforcements!
* When they don't require a key, actionable doors keep being openable by monsters upon approach (contrary to the player who must touch them and hit the action key), which gives the baddies a slight gameplay advantage.

# Action key
The action key is the `ENTER` key by default.
You can customize it and bind any key you like (e.g. `A`) by typing the following command in the console:
`BIND A "IMPULSE 14"`

# Advanced customization of the proximity detection sphere
An actionable entity has to be touched by the player so that it can detect the pressing of the action key. But if the entity is exceptionally large, even if it's touched its mins coordinates might still be pretty far away from the player entity's origin: so far away that the game engine is lured into believing that the touching isn't occurring, and the action key isn't taken into account. It can happen with very tall doors.
The default max distance at which the engine looks for touching entities is 260 units around the player's origin. The radius of this proximity detection sphere can be overriden by the integer value set in the worldspan's `actionable` value.

# Player's facing direction
The direction the player is facing matters for actionable entities.

Here are the supported cases…

## If the actionable entity is a trigger:

* Case 1: The trigger is not oriented, then any player facing direction is ok.
* Case 2: The trigger is oriented, then the player facing direction must be relevant. The required accuracy is higher than the usual accuracy for non actionable triggers: for them the accuracy is 0, which means the player can look up to 90° away from the ideal direction. Here the accuracy used is more precise: 0.6.

## Else if the actionable entity is solid (button, door…):

* Case 1: The play* er is standing on the thing. that is therefore a floor plate, then never mind the facing direction.
* Case 2: The player has the entity under their crosshair. This case is useful with a wide door: the player may be right in front of it although its center of gravity is not in view (see case 3).
* Case 3: The player is roughly facing the entity center of gravity's (x z) coordinates (accuracy: 0.6). This case is useful with a button: due to its relatively small size, the player may be right in front of its although their crosshair is missing it (see case 2).