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

The trampoline is composed of two parts: a trigger brush called trigger_trampoline, and a func_wall using any texture prefixed with {lattice from the rm_mechanics wad; the trigger brush provides the actual functionality, while the func_wall is for visual presentation. Use brushes with skip on all sides except the top which uses the {lattice-prefixed texture, and turn it into a func_wall brush to enable transparency. Afterwards, create trigger_trampoline brushes that encompass the floorspace of the func_wall you just created.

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

### spawnflags

Both of these spawnflags are courtesy of **bmFbr**, who reworked the trampoline code in version 1.1.

The "bounce on touch" spawnflag makes entities bounce on top of the trigger instead of towards the face below, good for irregular surfaces.

The "disable bounds check" spawnflag changes the bounding box calculations in events where trampoline triggers are over clip brushes and normal solid traces cannot be performed. The code should automatically detect such cases but the spawnflag is available to enforce it just in case.

### speed
Specifies which is the minimum absolute vertical speed (integer > 0) required by anything falling down on the trampoline to actually bounce (applies to player, monsters and grenades only). Below this value, the fallee lands normally without bouncing as on any regular floor (but takes no fall damage, if a player).

Give it the special -1 value to inhibit the bounce behavior. Only the "cushion effect" will then apply (the fact that the player landing on a trampoline never takes fall damage).

### punchangle
Contributed by **bmFbr**, the punchangle property is a new field that lets you force a certain angle to make the player bounce towards, overriding the default trajectory determined by the downwards trace. If unset, entities bounce in the direction of the face they hit, or straight upwards if the 'bounce on touch' flag is set. It's recommended to keep the yaw angle close to 90 for a more effective bouncing.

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
