# Presentation

![image](https://user-images.githubusercontent.com/72394209/199227950-b75288b1-4b55-4f84-9bc2-555f7e82039a.png)

Visually identical to a trampoline, instead of being on the floor a wiremesh is always found on either a wall or ceiling, making its purpose clear from context. It provides full freedom to move across walls and even ceilings in all directions. Moving across a wiremesh is as simple as using the jump button while your view angle faces the wiremesh. To detach from a wiremesh, simply look away from the surface you're holding onto and press jump to release yourself.

# How to create a wiremesh

![image](https://user-images.githubusercontent.com/72394209/199228702-080a56b7-a8a5-4a66-99d8-2c8016db0b68.png)

Much like trampolines, wiremeshes come in two parts: the trigger_wiremesh brush, and the func_wall brush that, like with trampolines, uses a texture prefixed with {lattice, with skip on all non-visible sides. The trigger_wiremesh should likewise cover the surface area of the func_wall, with a 4 or 8-unit thickness extending from the surface of the func_wall.

Due to engine limitations, non-axial wiremeshes - ones made of non-cubic brushes and/or ones rotated at angles that are not multiples of 90 - will not behave as expected; instead, a bounding box will be created to surround the extents of the brush. However, it is still possible to create non-axial wiremeshes (and even curved ones) that function as intended by placing multiple trigger_wiremesh brushes in a staircase pattern approximating the desired angle.

## Entity details: trigger_wiremesh
Caveat: this entity can be tweaked in various ways, from how it sounds to how it operates. We recommend keeping these settings at their defaults unless you have a good reason to change them, as the player will be expecting their normal functionality when they see them in most cases. For advanced mapping, more tricky topics are detailed at the bottom of this page...

### noise, noise2, noise3, noise4
Specifies custom sound files to play for the wiremesh climbing sounds. If any of these are set, this will override the "sounds" setting. If more than one of these are set, the various sounds will be played at random.

### sounds
Specifies a sound to play as the player traverses the wiremesh. Default is 0.

0. Clanging metal (default)
1. Vines/plants
2. Sticky substance
3. Retro
4. Wood

### speed
Speed at which the player travels along the wiremesh; default 300.

# Events support
It is possible to give a wiremesh targets by setting the usual target to target4 and/or killtarget(2) properties.
All those targets will be fired in 2 occasions:
* Player enters wiremesh physics (starts climbing/being hung)
* Player exits wiremesh physics (stops climbing/being hung)

As soon as the player has entered wiremesh physics and until they exit, their **state** property gets the STATE_RM_CLIMBING flag value (float equivalent: 16).

All the wiremesh targets are fired both upon enter and exit. To filter out what the situation occurring is, use trigger_filter on player's state.
