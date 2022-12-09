Each of the three mechanics can be tweaked in various ways, from how they sound to how they operate. We recommend keeping these settings at their defaults unless you have a good reason to change them, as the player will be expecting their normal functionality when they see them in most cases.

# trigger_wiremesh

## noise, noise2, noise3, noise4
Specifies custom sound files to play for the wiremesh climbing sounds. If any of these are set, this will override the "sounds" setting. If more than one of these are set, the various sounds will be played at random.

## sounds
Specifies a sound to play as the player traverses the wiremesh. Default is 0.

0. Clanging metal (default)
1. Vines/plants
2. Sticky substance
3. Retro
4. Wood

## speed
Speed at which the player travels along the wiremesh; default 300.

# func_hook
## mdl
Specifies a custom model for the tracer. For best results, the custom model should be extremely thin, with the part of the mesh facing the player oriented towards the X-axis.

## noise
Specifies a custom sound file to play for when the player attaches onto the lightpanel.

## noise2
Specifies a custom sound file to play for while the player is currently using the lightpanel.

## noise3
Specifies a custom sound file to play for when the player detaches from the lightpanel.

## noise4
Specifies a custom sound file to play for when the player enables the lightpanel.

## noise5
Specifies a custom sound file to play for when the player disables the lightpanel.

## sounds
Specifies a preset collection of sounds for attaching to, detaching from, using, enabling, and disabling lightpanels.

0. Electric (default)
1. Magical

## speed
Speed at which the lighthook pulls the player (not the hook itself, which is infinitely fast); default 500.

## style
Determines the color of the lighthook beam. Default is 0.

0. Yellow (default)
1. Blue
2. Orange

## target
Point to an info_notnull to make that entity the mandatory origin of the hook ray, no matter where the player was aiming. Visually nicer for not repeating lightpanel textures.

## targetname
By default, lightpanels are enabled and ready-to-use on map startup. If a targetname is specified, the lightpanel will be disabled on map start, and must be activated by an external trigger.
