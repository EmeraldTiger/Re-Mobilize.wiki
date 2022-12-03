In addition to the new movement-based mechanics forming the core concept of Re:Mobilize, the mod also embarks a few discreet quality-of-life improvements which were overlooked in progs_dump 3.0 on which this mod is based. They don't fundamentally change the mod's DNA but simply make a few things easier.

# Custom keys HUD inventory (work in progress, not available yet)
In progs_dump 3.0 when the player picked up a custom key, they have no visual indication the key was added to their inventory since custom keys are a progs_dump 3.0 addition for which, by definition, there is no dedicated slot in Quake's vanilla HUD.
In Re:Mobilize, to keep track of the custom keys they're holding, the player can now see them in the top right part of their screen as a visual reminder.

You can have a pretty fine control on how this secondary HUD looks like.

* Each inventory item there uses the custom key model by default, but this can be overridden thanks to the mdl_head property. Reasons for not using the original model stored in the mdl property can be many: the in-game model may not fit in size for a HUD display and a reduced version should be used instead, or a non-spinning version, or a greyscale version, or a 2D representation in the form of a sprite, etc.
* The model in the mdl property may be fine for HUD display, except it's not centered within its bounding box. If the model centering is not homogeneous among all the custom keys, the HUD may look ugly as soon as there are several keys in the inventory. You can then use the view_ofs property to compensate the model's de-centering (this compensation is taken into account in the HUD only, the in-game model is not affected).
* If you're not happy with the HUD starting in the upper right part of the screen and expanding downwards, you can change the default hud_origin & hud_offset vector properties in worldspan. hud_origin is where on screen the HUD starts relatively to the player (place where the first inventory item appears). hud_offset is the offset applied to the following items, one relatively to the previous other. Changing those values allows an inventory expanding rightwards from the top left part of the screen, for example (poor idea since it's where the game messages are printed, by the way).

Please note that:
1. The HUD can display up to 5 custom keys at a given time. If your map is designed in such a way that a 6th key might be picked up whereas the HUD inventory is already full, that key will NEVER show up in the HUD inventory, even if slots are freed by using the corresponding keys. So it's important to design your map in such a way that the custom keys inventory will never contain more than 5 custom keys simultaneously. Game-wise it would work (under the hood the player is able to hold up to 23 custom keys) but since the HUD inventory can't follow, it would be visually inconsistent. So better don't.
2. As its name suggests, the custom keys HUD inventory applies to custom keys only: the good old silver and gold keys are not concerned, as they already appear in Quake's standard HUD. Good news: that means they won't occupy 2 of the (only) 5 available slots!

# Debris
Progs_dump 3.0's breakable entities func_fall2 and func_breakable explode in debris using the hard-coded "progs/debris.mdl" asset. For func_fall2 it is not customizable at all. For func_breakable it is, but as soon as you go for custom debris models, there's a lot more you have to customize as well. There is no intermediate mode where you can rely on the basic native behavior (which is easy to set up), while having only the debris model be customized.
Re:Mobilize remedies this by letting you provide a custom mdl_debris property to either func_fall2 or func_breakable. If not set, then the default "progs/debris.mdl" applies. Note that your custom model may have several skins. If so, the skin number is specified through the entity's style property.

Skins are the main reason for this addition. The way func_breakable works in progs_dump 3.0 is simple and efficient, and usually the default "progs/debris.mdl" does the job fine (except maybe for certain types of materials like glass for which big chunks could feel out of place). But it has only 32 available skins (which is the maximum a model can hold for technical reasons), and while it may sound like a lot, it actually means very few. It is very likely that you'll run into a situation where none of the preset skins will suitably match your breakable wall texture. Then set up a model of your own in the mdl_debris property. It can even be the same model as "progs/debris.mdl", simply with a new custom skin, or set of (up to 32) skins.

Note that, unlike progs_dump 3.0, custom debris models can also have several skins (also use the func_breakable's style property to choose which one).

In addition to skin, another visual imrovement is that, no matter if they're custom or standard, the debris models in Re:Mobilize take the alpha value of the func_fall2 or func_breakable entity they come from. So a breakable translucent window will have accordingly translucent chunks bouncing away.

When bouncing, debris may emit a specific bouncing sound by setting the func_breakable's snd_hit property (path to custom wav file).

Independently, they can now also (optionally) hurt on touch thanks to setting the func_breakable's dmg_take property (amount of damage).
If so, they may or may not damage adjacent func_breakables for cascading destruction (new "Cascading destruction" spawnflag).

# misc_model fix
progs_dump 3.0 handles misc_model's state through 2 properties (.state and .estate). The way the state checks were performed could lead to behavior inconsistencies.

# Respawnable goodies
In progs_dump 3.0, goodies can be triggered to spawn on activation only. After that first activation, they either adopt the vanilla Quake behavior or (if .ritem is set to 1) respawn regularly afterwards according to a timer (with a possible respawn count limit).

Re:Mobilize brings an additional option for more control: if .ritem is set to 2, the same goodie can be triggered to spawn as many times as you like. Like before, a goodie can be respawned only if grabbed previously; you cannot spawn instances again and again, only one by one. But unlike the .ritem|1 way, this is not anymore a hybrid "decide only once, then automatic timer" situation but a fully managed "decide each time" situation.

A typical use case for this feature is when shooting is required, like the player is trapped in a room where the only way out is a door triggered by a shootable button. To avoid a soft lock, it's necessary to check the player's ammo inventory thanks to trigger_filter and, if empty, spawn shells... And do it as many times as necessary to avoid a situation where the player would pick up the shells, shoot at random targets and waste their supplies, before eventually spotting the shoot button when having run out of ammo again... while still being able to stop the respawn as soon as the door was open, to avoid a never ending source of ammunition.

# Secret doors
Mappers can now specify a speed and lip just like regular doors.

A new **state** property tracks the opening state of the door:

0. Closed (default)
1. Half way (when the first move has completed)
2. Open (when the second move has completed)
3. Half way back (when the door has returned half way during its closing sequence)

This allows to trigger events when the secret door is in a certain state thanks to trigger_filter.

# trigger_filter improvements
The progs_dump 3.0 implementation was susceptible to give false positives and trigger its targets unduly in corner cases. It was fixed.

trigger_filter can now check the player's ammo_shells, ammo_nails, ammo_rockets and ammo_cells fields to figure out their inventory of each ammo type and trigger refill or whatever if needed.

trigger_filter can also check an entity's maxbounce property. This integer property is incremented by 1 whenever the entity bounces, either because it's its natural behavior (grenade) or because it bounced on a trigger_trampoline (player, monster, grenade). In case you'd want to trigger things to happen depending on how many time something bounced...

Also supported: .frame property (notably useful to trigger something when a misc_model has accomplished an animation sequence).

# trigger_random
Coming straight from [Inky's memorable **Church of the Unholy** must-play Quake mod](https://www.youtube.com/watch?v=kJ9LreBqdOE), this new trigger randomly triggers only one of its targets.

Eligible target entities are only those which are not inactive and whose targetname property matches trigger_random's target property.
Entities whose targetname2, targetname3 or targetname4 matches trigger_random's target property are not taken into account.
If trigger_random has target2, target3, target4, killtarget or killtarget2, those are treated like usual targets and are all fired each time trigger_random is used.

Use spawnflag 1-Consume to "consume" the triggered target and keep it from being chosen again the next time if trigger_random is used again.
The triggered entity is discarded from the choice list by having its entity state set to inactive.
If you want to it to return to the choice list later on, simply reactivate it by means of target_setstate.

You can adjust how likely a target will be fired by giving it a .impulse (it's its "weight", in terms of probabilities).
If at least 1 target has an impulse, the others should have one too (defaulting to 1 anyway if not set).
So in order to get every target the same chance of being chosen, give them no .impulse and they'll all be 1.

Example: 3 targets of impulse respectively 3, 2 and 1 --> Total cumulated impulse is 6 so the 1st target will have half chances to be chosen, the 2nd 1/3 chances and the third 1/6 chances.

# trigger_take_weapon improvements
The vanilla behavior of this trigger in progs_dump 3.0 is described as such:
_Remove shotgun on touch. Place at info_player_start for an axe only spawn._
_Make sure and add a weapon_shotgun to your map!_

This is still possible, but you can now also remove one or several weapons of your choice (except for the axe) and/or control the player's ammo inventory.

The new Re:Mobilize behavior takes the precedence over the vanilla behavior if any of spawnflags, ammo_shells, ammo_nails, ammo_rockets or ammo_cells has a value > 0.
Once the job done, the trigger becomes inactive (it can be reactivated later thanks to target_setstate if needed).

**spawnflags** tells what weapon(s) to take from the player's inventory.

**style** tells what to do with the ammo fields having a value > 0 (values <= 0 are ignored): add/subtract the value relatively to the current inventory value or set the absolute inventory value.

If needed, the ammo values are cut off to always stay in the legal [0..100] range ([0..200] for nails).

# Visited maps
This feature is intended for collaborative mods featuring a custom start map serving as a central hub from which the player gets access to each of the mod's maps. This very common pattern is a hacky way of reusing the vanilla start map's functioning and it's pretty frequent that it suffers from two flaws:
1. For awkward hacky technical reasons, the player is artificially forced to grab a rune in the start map.
2. When returning to the start map, the player has no visual clue about which map(s) they visited already. If there are lots of them and they all have similar looking portals, keeping track can quickly become a loosing battle (especially if the player plays the mod over several days).

Re:Mobilize polishes the player experience by removing any need of collecting a rune and by offering a nice and easy way to mark already visited portals in the start map. To mark a portal as visited, simply give its trigger_changelevel entity a target (or targets and/or killtarget(s)) as you'd do with any regular trigger. Those targets will be fired upon return to the start map: a texture will change, a light will switch on or off, a door will close or whatever you want to give a visual clue that the portal was already used.
