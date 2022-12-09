# Presentation

![image](https://user-images.githubusercontent.com/72394209/199228011-94955950-422c-4da6-adbb-588d8aa21867.png)

These glowing panels have a distinctive pattern. In base-themed maps they look like glowing grids, whereas in medieval and runic maps they take the appearance of glowing runes. Whenever the player sees a lightpanel, they can latch onto it and propel themselves towards it simply by looking at any point on the surface of the panel and holding the hook button (default binding RMB/Right Mouse Button). When the player looks at a lightpanel, a large red indicator will appear on the screen, showing where the lighthook beam will fire. Unlike many standard grappling hooks seen in other mods, lighthooks instantly attach to their target, so there is no need to wait for the hook to travel; however, the player will still move toward the panel at a finite speed while being pulled. At any time, the player can detach from a lightpanel by releasing the hook button. Some lightpanels are disabled at first and must be enabled by triggers.

# How to create a lightpanel

![image](https://user-images.githubusercontent.com/72394209/199228751-deaadb65-b9f4-48c3-8eb5-c3be8eaf1904.png)

Unlike the other two mechanics, lightpanels are a func_ entity rather than a trigger_ entity; in this case, the func_hook. The func_hook should be textured with a texture starting with +0hook_; do not use any of the other hook textures in the wad. It should be placed in such a way that only one face of the lightpanel is visible, so carve out a space for it and place the brush inside of it. For added effect, place a colored light source next to the lightpanel to make it appear as if it is giving off light, with the color matching the texture chosen. Make sure to also set the "style" key to match the color of the lightpanel as well. The entity is coded to be enabled by default if no targetname is assigned to it, so despite appearing disabled in the editor, it will be displayed with the animated grid texture in-game. If a targetname is assigned to a func_hook, the entity will be disabled in-game until something triggers it; if you do this and are adding a light the light source should start off and be triggered alongside the lightpanel.

You may want to use a custom texture for the lightpanel, and that custom texture might not represent a repeating pattern as the standard textures do, but a representational drawing instead, like a target or eye pattern. If so, it's probably visually better if, no matter where the player aims on the surface, the hook ray always comes from the eye. You can achieve this effect by using func_hook's target property and giving it the targetname value of an info_notnull entity. The ray origin will then come from the info_notnull origin (make sure that this origin is on the texture plane for a natural visual outcome).

# Events support
It is possible to give a lightpanel targets by setting the target2 to target4 and/or killtarget(2) properties (⚠ Caution: avoid the target property as it's reserved for setting a fixed ray source -see above).

All those targets will be fired in 4 occasions:
* Player starts aiming at the lightpanel
* Player stops aiming at the lightpanel
* Player hooks on the lightpanel
* Player unhooks from the lightpanel

Each of those events adds a specific value to the player's state property. Those values are respectively STATE_RM_AIMING (32), STATE_RM_UNAIMING (64), STATE_RM_HOOKING (128) and STATE_RM_UNHOOKING (256).

All the lightpanel targets are fired each time any of the events above occurs, which is a lot. Then comes the leverage of trigger_filter.

The recommended setup consists in having your lightpanel target a trigger_filter reacting to the activator's state property to filter the event you're interested in, itself pointing to the final intended target.

# Aim only

It is possible to divert the lightpanel from its primary purpose by setting the "Aim only" spawnflag. With this spawnflag checked, a lightpanel doesn't pull the player anymore when the HOOK key is pressed, while keeping its other features: ability to be aimed at by the player, to display a visual tracer (or not, if you set the tracer model to "progs/s_null.spr") and to trigger targets upon events (see above).

In conjunction with exploiting the STATE_RM_AIMING event, that special setting may turn the lightpanel into an interesting (and a bit different) variant of progs_dump's trigger_look.