In addition to the new movement-based mechanics forming the core concept of Re:Mobilize, the mod also embarks a few discreet quality-of-life improvements which were overlooked in progs_dump 3.0 on which this mod is based. They don't fundamentally change the mod's DNA but simply make a few things easier.

# Custom debris
Progs_dump 3.0's breakable entities func_fall2 and func_breakable explode in debris using the hard-coded "progs/debris.mdl" asset. For func_fall2 it is not customizable at all. For func_breakable it is, but as soon as you go for custom debris models, there's a lot more you have to customize as well. There is no intermediate mode where you can rely on the basic native behavior (which is easy to set up), while having only the debris model be customized.
Re:Mobilize remedies this by letting you provide a custom mdl_debris property to either func_fall2 or func_breakable. If not set, then the default "progs/debris.mdl" applies. Note that your custom model may have several skins. If so, the skin number is specified through the entity's style property.

Skins are the main reason for this addition. The way func_breakable works in progs_dump 3.0 is simple and efficient, and usually the default "progs/debris.mdl" does the job fine (except maybe for certain types of materials like glass for which big chunks could feel out of place). But it has only 32 available skins (which is the maximum a model can hold for technical reasons), and while it may sound like a lot, it actually means very few. It is very likely that you'll run into a situation where none of the preset skins will suitably match your breakable wall texture. Then set up a model of your own in the mdl_debris property. It can even be the same model as "progs/debris.mdl", simply with a new custom skin, or set of (up to 32) skins.

Also note that, unlike progs_dump 3.0, no matter if they're custom or standard, the debris models in Re:Mobilize take the alpha value of the func_fall2/func_breakable entity they come from. So a breakable translucent window will have accordingly translucent chunks bouncing away.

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

# Visited maps
This feature is intended for collaborative mods featuring a custom start map serving as a central hub from which the player gets access to each of the mod's maps. This very common pattern is a hacky way of reusing the vanilla start map's functioning and it's pretty frequent that it suffers from two flaws:
1. For awkward hacky technical reasons, the player is artificially forced to grab a rune in the start map.
2. When returning to the start map, the player has no visual clue about which map(s) they visited already. If there are lots of them and they all have similar looking portals, keeping track can quickly become a loosing battle (especially if the player plays the mod over several days).

Re:Mobilize polishes the player experience by removing any need of collecting a rune and by offering a nice and easy way to mark already visited portals in the start map. To mark a portal as visited, simply give its trigger_changelevel entity a target (or targets and/or killtarget(s)) as you'd do with any regular trigger. Those targets will be fired upon return to the start map: a texture will change, a light will switch on or off, a door will close or whatever you want to give a visual clue that the portal was already used.