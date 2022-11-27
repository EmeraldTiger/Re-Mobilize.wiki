Provided with Re:Mobilize is a .fgd file called remobilize.fgd, which can be loaded by any popular level editing program such as TrenchBroom. These will load the entity definitions for all three of the new mechanics. Also provided is a .wad file called rm_mechanics.wad, which includes the standard textures used by the mechanics. Once these are loaded, you will have the necessary tools to start building maps with these new mechanics. 

NOTE: The following screenshots were taken in TrenchBroom, but will apply just as well to any other editor you may use.

# Creating Trampolines

![image](https://user-images.githubusercontent.com/72394209/199228643-1934fb36-6269-4df2-9124-45ababe4ed14.png)

The trampoline is composed of two parts: a trigger brush called trigger_trampoline, and a func_wall using any texture prefixed with {lattice from the rm_mechanics wad; the trigger brush provides the actual functionality, while the func_wall is for visual presentation. Use brushes with skip on all sides except the top which uses the {lattice-prefixed texture, and turn it into a func_wall brush to enable transparency. Afterwards, create trigger_trampoline brushes that encompass the floorspace of the func_wall you just created, but which extend out about 32 units from the top surface of the func_wall. The additional height here may cause the trigger_trampoline brush to be slightly taller than the floor around it. This is necessary as due to the way movement calculations are done in Quake, it is possible for a trampoline not to launch the player if the brush is too thin. 32 units above the actual trampoline surface is enough to prevent this bug from happening, while also still appearing correct - if the brush is too tall then the player will clearly appear to be bouncing in mid-air, but at a moderately short height, this will not be noticeable. You may also want to make the outer perimeter of the trigger_trampoline brush not entirely cover the func_wall, but leave a 16-unit clearance on all sides, as if it is all the way out then players might end up bouncing on the very edges next to the trampoline, rather than the trampoline itself.

By adjusting a trampoline's speed property, you tell which is the minimum absolute vertical speed (integer > 0) required by anything falling down on the trampoline to actually bounce (applies to player, monsters and grenades only). Below this value, the fallee lands normally without bouncing as on any regular floor (but takes no fall damage, if a player). You can set up a trampoline to never bounce by setting speed to -1. Only the "cushion effect" will then apply (the fact that the player landing on a trampoline never takes fall damage).

## Events support
It is possible to give a trampoline targets by setting the usual target to target4 and/or killtarget(2) properties.
All those targets will be fired in 2 occasions:
* landing softly on the trampoline (cushion effect)
* bouncing on the trampoline

The first event is referred to as STATE_RM_CUSHIONED and has the float value 2. It happens when the player lands on a trampoline without having the JUMP key pressed.
The second event is referred to as STATE_RM_BOUNCING and has the float value 4. It happens when the player lands on a trampoline while having the JUMP key pressed, but also when anything bounce-able (which is not the player) lands on the trampoline (a monster or a grenade).
The STATE_RM_CUSHIONED or STATE_RM_BOUNCING float value is added to the **state** flag property of the entity being cushioned (player only) or bouncing. Note that the player can either be cushioned or bounce, but not both at the same time.

All the trampoline targets are fired each time in all of those situations, which is a lot. Then comes the leverage of trigger_filter.

The recommended setup consists in having your trampoline target a first trigger_filter reacting to the activator's state property matching either STATE_RM_CUSHIONED or STATE_RM_BOUNCING (depending of what you want) and pointing to a second trigger_filter reacting to only a specific classname or health value, if needed, and then only pointing to the final intended target, which is therefore triggered only when the whole set of required conditions is met, and not every time as if the trampoline would target it directly.

# Creating Wiremeshes

![image](https://user-images.githubusercontent.com/72394209/199228702-080a56b7-a8a5-4a66-99d8-2c8016db0b68.png)

Much like trampolines, wiremeshes come in two parts: the trigger_wiremesh brush, and the func_wall brush that, like with trampolines, uses a texture prefixed with {lattice, with skip on all non-visible sides. The trigger_wiremesh should likewise cover the surface area of the func_wall, with a 4 or 8-unit thickness extending from the surface of the func_wall.

Due to engine limitations, non-axial wiremeshes - ones made of non-cubic brushes and/or ones rotated at angles that are not multiples of 90 - will not behave as expected; instead, a bounding box will be created to surround the extents of the brush. However, it is still possible to create non-axial wiremeshes (and even curved ones) that function as intended by placing multiple trigger_wiremesh brushes in a staircase pattern approximating the desired angle.

## Events support
It is possible to give a wiremesh targets by setting the usual target to target4 and/or killtarget(2) properties.
All those targets will be fired in 2 occasions:
* Player enters wiremesh physics (starts climbing/being hung)
* Player exits wiremesh physics (stops climbing/being hung)

As soon as the player has entered wiremesh physics and until they exit, their **state** property gets the STATE_RM_CLIMBING flag value (float equivalent: 16).

All the wiremesh targets are fired both upon enter and exit. To filter out what the situation occurring is, use trigger_filter on player's state.

# Creating Lightpanels

![image](https://user-images.githubusercontent.com/72394209/199228751-deaadb65-b9f4-48c3-8eb5-c3be8eaf1904.png)

Unlike the other two mechanics, lightpanels are a func_ entity rather than a trigger_ entity; in this case, the func_hook. The func_hook should be textured with a texture starting with +0hook_; do not use any of the other hook textures in the wad. It should be placed in such a way that only one face of the lightpanel is visible, so carve out a space for it and place the brush inside of it. For added effect, place a colored light source next to the lightpanel to make it appear as if it is giving off light, with the color matching the texture chosen. Make sure to also set the "style" key to match the color of the lightpanel as well. The entity is coded to be enabled by default if no targetname is assigned to it, so despite appearing disabled in the editor, it will be displayed with the animated grid texture in-game. If a targetname is assigned to a func_hook, the entity will be disabled in-game until something triggers it; if you do this and are adding a light the light source should start off and be triggered alongside the lightpanel.

You may want to use a custom texture for the lightpanel, and that custom texture might not represent a repeating pattern as the standard textures do, but a representational drawing instead, like a target or eye pattern. If so, it's probably visually better if, no matter where the player aims on the surface, the hook ray always comes from the eye. You can achieve this effect by using func_hook's target property and giving it the targetname value of an info_notnull entity. The ray origin will then come from the info_notnull origin (make sure that this origin is on the texture plane for a natural visual outcome).

## Events support
It is possible to give a lightpanel targets by setting the target2 to target4 and/or killtarget(2) properties (⚠ Caution: avoid the target property as it's reserved for setting a fixed ray source -see above).

All those targets will be fired in 4 occasions:
* Player starts aiming at the lightpanel
* Player stops aiming at the lightpanel
* Player hooks on the lightpanel
* Player unhooks from the lightpanel

Each of those events adds a specific value to the player's state property. Those values are respectively STATE_RM_AIMING (32), STATE_RM_UNAIMING (64), STATE_RM_HOOKING (128) and STATE_RM_UNHOOKING (256).

All the lightpanel targets are fired each time any of the events above occurs, which is a lot. Then comes the leverage of trigger_filter.

The recommended setup consists in having your lightpanel target a trigger_filter reacting to the activator's state property to filter the event you're interested in, itself pointing to the final intended target.

## Aim only

It is possible to divert the lightpanel from its primary purpose by setting the "Aim only" spawnflag. With this spawnflag checked, a lightpanel doesn't react anymore to the HOOK key and is not able to take the player anywhere, while keeping its other features: ability to be aimed at by the player, to display a visual tracer (or not, if you set the tracer model to "progs/s_null.spr") and to trigger targets when the player starts or stops aiming at it.

That special settings makes the lightpanel an interesting (and a bit different) variant of progs_dump's trigger_look.