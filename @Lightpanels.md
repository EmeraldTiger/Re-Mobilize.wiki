# Presentation

![image](https://user-images.githubusercontent.com/72394209/199228011-94955950-422c-4da6-adbb-588d8aa21867.png)

These glowing panels have a distinctive pattern. In base-themed maps they look like glowing grids, whereas in medieval and runic maps they take the appearance of glowing runes. Whenever the player sees a lightpanel, they can latch onto it and propel themselves towards it simply by looking at any point on the surface of the panel and holding the hook button (default binding RMB/Right Mouse Button). When the player looks at a lightpanel, a large red indicator will appear on the screen, showing where the lighthook beam will fire. Unlike many standard grappling hooks seen in other mods, lighthooks instantly attach to their target, so there is no need to wait for the hook to travel; however, the player will still move toward the panel at a finite speed while being pulled. At any time, the player can detach from a lightpanel by releasing the hook button. Some lightpanels are disabled at first and must be enabled by triggers.

Lightpanels can also be used with advanced setups drastically changing their behavior and bringing some brand new gameplay flavors! (see at the bottom of this page).

NOTE:

The lighthook is bound to mouse2 by default, however you can change this binding to something else if you wish. To do this, type in the following in the console:

`bind X +hook`

Where X is the desired key (e.g. A, B, C, mouse2, mouse3, etc.)

# How to create a lightpanel

![image](https://user-images.githubusercontent.com/72394209/199228751-deaadb65-b9f4-48c3-8eb5-c3be8eaf1904.png)

Unlike the other two mechanics, lightpanels are a func_ entity rather than a trigger_ entity; in this case, the func_hook. The func_hook should be textured with a texture starting with +0hook_; do not use any of the other hook textures in the wad. It should be placed in such a way that only one face of the lightpanel is visible, so carve out a space for it and place the brush inside of it. For added effect, place a colored light source next to the lightpanel to make it appear as if it is giving off light, with the color matching the texture chosen. Make sure to also set the "style" key to match the color of the lightpanel as well. The entity is coded to be enabled by default if no targetname is assigned to it, so despite appearing disabled in the editor, it will be displayed with the animated grid texture in-game. If a targetname is assigned to a func_hook, the entity will be disabled in-game until something triggers it; if you do this and are adding a light the light source should start off and be triggered alongside the lightpanel.

You may want to use a custom texture for the lightpanel, and that custom texture might not represent a repeating pattern as the standard textures do, but a representational drawing instead, like a target or eye pattern. If so, it's probably visually better if, no matter where the player aims on the surface, the hook ray always comes from the eye. You can achieve this effect by using func_hook's target property and giving it the targetname value of an info_notnull entity. The ray origin will then come from the info_notnull origin (make sure that this origin is on the texture plane for a natural visual outcome).

## Entity details: func_hook
Caveat: this entity can be tweaked in various ways, from how it sounds to how it operates. We recommend keeping these settings at their defaults unless you have a good reason to change them, as the player will be expecting their normal functionality when they see them in most cases. For advanced mapping, more tricky topics are detailed at the bottom of this page...

### distance
Specifies the minimum distance between the player and lightpanel for the tracer model to show up (300 units default). Useful to reduce the distance in cramped spaces (notably for aim-only lightpanels). Use in conjunction with lip.

### lip
Specifies how many units away from the player the tracer model shows up in front of them (200 units default). Likely needs to be adjusted when customizing distance to prevent the tracer from showing up behind the lightpanel and remaining unseen.

### mdl
Specifies a custom model for the tracer. For best results, the custom model should be extremely thin, with the part of the mesh facing the player oriented towards the X-axis.

### noise
Specifies a custom sound file to play for when the player attaches onto the lightpanel.

### noise2
Specifies a custom sound file to play for while the player is currently using the lightpanel.

### noise3
Specifies a custom sound file to play for when the player detaches from the lightpanel.

### noise4
Specifies a custom sound file to play for when the player enables the lightpanel.

### noise5
Specifies a custom sound file to play for when the player disables the lightpanel.

### sounds
Specifies a preset collection of sounds for attaching to, detaching from, using, enabling, and disabling lightpanels.

0. Electric (default)
1. Magical

### spawnflags
Those custom setups change how a lightpanel behaves.
1. Aim only
2. Player noclip
4. Non rotating tracer

'Non rotating tracer' prevents the tracer from rotating. The others are detailed in the next sections of this document.

### speed
Speed at which the lighthook pulls the player (not the hook itself, which is infinitely fast); default 500.

### style
Determines the color of the lighthook beam. Default is 0.

0. Yellow (default)
1. Blue
2. Orange

### target
Point to an info_notnull to make that entity the mandatory origin of the hook ray, no matter where the player was aiming. Visually nicer for not repeating lightpanel textures.

### targetname
By default, lightpanels are enabled and ready-to-use on map startup. If a targetname is specified, the lightpanel will be disabled on map start, and must be activated by an external trigger.

### netname
If the name of this field is shared with a target_autohook's corresponding netname field, can be used to forcefully hook players, monsters, and items. See [target_autohook](https://github.com/EmeraldTiger/Re-Mobilize/wiki/target_autohook) for more information.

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

# Player noclip

This spawnflag makes the lightpanel non solid for the player. When the player would normally bump into the lightpanel surface, they will instead be propelled through it like by a slingshot, keeping all their momentum.

This spawnflag can be combined with 'Aim only' and a "progs/s_null.spr" tracer to turn a lightpanel into a force field: it acts like a wall the player can pass through but neither the monsters nor the weapon shots. The player can therefore gain an invulnerable protection against their melee or range opponents. On the other hand they can't shot them from the safe place and must take the risk of leaving the protected area to fight.

The combinations can be summed up this way:
```
                       +-------------------------+-----------------------+
                       | Player noclip unchecked | Player noclip checked |
  +--------------------+-------------------------+-----------------------+
  | Aim only unchecked | Classic lightpanel      | Slingshot lightpanel  |
  +--------------------+-------------------------+-----------------------+
  | Aim only checked   | Aim-only panel          | Force field           |
  +--------------------+-------------------------+-----------------------+
```

# Auto/forced hooking

Make sure to read the description of the [target_autohook](https://github.com/EmeraldTiger/Re-Mobilize/wiki/target_autohook) entity for even wilder setups!