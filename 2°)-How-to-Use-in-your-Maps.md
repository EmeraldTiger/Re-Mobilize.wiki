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