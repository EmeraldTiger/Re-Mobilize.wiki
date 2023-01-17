# Presentation

![image](https://user-images.githubusercontent.com/72394209/199227913-c33a1bb9-05f4-4d44-ab4e-7fa688656e80.png)

Constructed from a highly elastic configuration of super-durable intersecting wires, this latticework surface gives the player an upwards boost proportional to the speed at which they fall onto it, much like a real-life trampoline. In other words, bigger falls mean bigger jumps. Furthermore, the player's current angle and forward velocity will be carried over, enabling players to cross large gaps with little effort. Hold the jump button as you land in order to ensure you are thrust into the air; you can release the jump button at any time to stop bouncing if needed. Trampolines also act as cushions for falls, so a player can land on one from any height without taking fall damage (you can even set up a trampoline so that it only acts as a cushion and doesn't bounce).

Monsters can also interact with trampolines, as they can jump from ledges and bounce across them:

[![Re:Mobilize: Monsters and trampoline interaction test](https://img.youtube.com/vi/8uW6Rjdpx2I/0.jpg)](https://www.youtube.com/watch?v=8uW6Rjdpx2I)

Likewise, grenades are also affected by trampolines:

[![Re:Mobilize: Grenade and trampoline interaction test](https://img.youtube.com/vi/C0ouJ4zFpCE/0.jpg)](https://www.youtube.com/watch?v=C0ouJ4zFpCE)

(Click on the images to watch the short showcase videos)

# How to create a trampoline

![image](https://user-images.githubusercontent.com/72394209/199228643-1934fb36-6269-4df2-9124-45ababe4ed14.png)

The trampoline is composed of two parts: a trigger brush called trigger_trampoline, and a func_wall using any texture prefixed with {lattice from the rm_mechanics wad; the trigger brush provides the actual functionality, while the func_wall is for visual presentation. Use brushes with skip on all sides except the top which uses the {lattice-prefixed texture, and turn it into a func_wall brush to enable transparency. Afterwards, create trigger_trampoline brushes that encompass the floorspace of the func_wall you just created, but which extend out about 32 units from the top surface of the func_wall. The additional height here may cause the trigger_trampoline brush to be slightly taller than the floor around it. This is necessary as due to the way movement calculations are done in Quake, it is possible for a trampoline not to launch the player if the brush is too thin. 32 units above the actual trampoline surface is enough to prevent this bug from happening, while also still appearing correct - if the brush is too tall then the player will clearly appear to be bouncing in mid-air, but at a moderately short height, this will not be noticeable. You may also want to make the outer perimeter of the trigger_trampoline brush not entirely cover the func_wall, but leave a 16-unit clearance on all sides, as if it is all the way out then players might end up bouncing on the very edges next to the trampoline, rather than the trampoline itself.

By adjusting a trampoline's speed property, you tell which is the minimum absolute vertical speed (integer > 0) required by anything falling down on the trampoline to actually bounce (applies to player, monsters and grenades only). Below this value, the fallee lands normally without bouncing as on any regular floor (but takes no fall damage, if a player). You can set up a trampoline to never bounce by setting speed to -1. Only the "cushion effect" will then apply (the fact that the player landing on a trampoline never takes fall damage).

## Entity details: trigger_trampoline
Caveat: this entity can be tweaked in various ways, from how it sounds to how it operates. We recommend keeping these settings at their defaults unless you have a good reason to change them, as the player will be expecting their normal functionality when they see them in most cases. For advanced mapping, more tricky topics are detailed at the bottom of this page...

### elasticity
How much velocity is boosted after a bounce (ignoring gravity); default of 1 is perfectly elastic, values less than 1 will result in lower bounces, and values higher than 1 will provide a higher boost that is not physically possible. Small changes in elasticity greatly effect velocity; values between 0.9 and 1.1 are recommended, and the default of 1 should be used in almost all cases. If greater than 1, you are strongly urged to set maxbounce as well.

### maxbounce
The maximum vertical velocity that a player can achieve using the trampoline. Use of this is highly recommended if elasticity > 1, as otherwise the player will continue to gain upwards speed indefinitely. Default of 0 means no limit.

### noise
Specifies a custom sound file to play for the bounce sound. If set, this will override the "sounds" setting.

### noise2
Specifies a custom sound file to play for the soft landing (no bounce) sound. If set, this will override the "sounds" setting.

### sounds
Specifies a sound to play when the player bounces on the trampoline. Default is 0.

0. Vibrating metal (default)
1. Cloth/tapestry
2. Cartoon
3. Retro
4. Wood
5. Flesh

### speed
Specifies which is the minimum absolute vertical speed (integer > 0) required by anything falling down on the trampoline to actually bounce (applies to player, monsters and grenades only). Below this value, the fallee lands normally without bouncing as on any regular floor (but takes no fall damage, if a player).

Give it the special -1 value to inhibit the bounce behavior. Only the "cushion effect" will then apply (the fact that the player landing on a trampoline never takes fall damage).

### spawnflags
The "Angled" spawnflag, if enabled, overrides the default upwards orientation used by trampolines; instead, the game will trace a line from the origin of the entity that hit the trampoline downwards to the surface below. The angle at which the bouncing entity will travel will be based on the surface normal returned from this trace. This means that, if the trigger_trampoline brush is situated above an angled solid brush, the player will bounce off of it as they'd expect to, instead of directly upwards. This enables the creation of sloped/angled trampolines, but does **not** allow for wall or ceiling trampolines (a feature that will not be implemented due to potential confusion with wiremeshes), due to the downwards trace test, which would run parallel to a wall or away from the ceiling.

Due to engine limitations, non-axial trampolines - ones made of non-cubic brushes and/or ones rotated at angles that are not multiples of 90 - will not behave as expected; instead, a bounding box will be created to surround the extents of the brush. To create an angled trampoline, you'll need to use multiple separate trigger_trampoline brushes assembled in a staircase pattern, which closely approximate the shape/angle of the brush. As these are nonsolid, they'll be ignored by the downward trace.

# Events support
It is possible to give a trampoline targets by setting the usual target to target4 and/or killtarget(2) properties.
All those targets will be fired in 2 occasions:
* landing softly on the trampoline (cushion effect)
* bouncing on the trampoline

The first event is referred to as STATE_RM_CUSHIONED and has the float value 2. It happens when the player lands on a trampoline without having the JUMP key pressed.
The second event is referred to as STATE_RM_BOUNCING and has the float value 4. It happens when the player lands on a trampoline while having the JUMP key pressed, but also when anything bounce-able (which is not the player) lands on the trampoline (a monster or a grenade).
The STATE_RM_CUSHIONED or STATE_RM_BOUNCING float value is added to the **state** flag property of the entity being cushioned (player only) or bouncing. Note that the player can either be cushioned or bounce, but not both at the same time.

All the trampoline targets are fired each time in all of those situations, which is a lot. Then comes the leverage of trigger_filter.

The recommended setup consists in having your trampoline target a first trigger_filter reacting to the activator's state property matching either STATE_RM_CUSHIONED or STATE_RM_BOUNCING (depending of what you want) and pointing to a second trigger_filter reacting to only a specific classname or health value, if needed, and then only pointing to the final intended target, which is therefore triggered only when the whole set of required conditions is met, and not every time as if the trampoline would target it directly.
