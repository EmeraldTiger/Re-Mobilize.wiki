Each of the three mechanics can be tweaked in various ways, from how they sound to how they operate. We recommend keeping these settings at their defaults unless you have a good reason to change them, as the player will be expecting their normal functionality when they see them in most cases.

# trigger_trampoline
## elasticity
How much velocity is boosted after a bounce (ignoring gravity); default of 1 is perfectly elastic, values less than 1 will result in lower bounces, and values higher than 1 will provide a higher boost that is not physically possible. Small changes in elasticity greatly effect velocity; values between 0.9 and 1.1 are recommended, and the default of 1 should be used in almost all cases. If greater than 1, you are strongly urged to set maxbounce as well.

## maxbounce
The maximum vertical velocity that a player can achieve using the trampoline. Use of this is highly recommended if elasticity > 1, as otherwise the player will continue to gain upwards speed indefinitely. Default of 0 means no limit.

## noise
Specifies a custom sound file to play for the bounce sound. If set, this will override the "sounds" setting.

## noise2
Specifies a custom sound file to play for the soft landing (no bounce) sound. If set, this will override the "sounds" setting.

## sounds
Specifies a sound to play when the player bounces on the trampoline. Default is 0.

0. Vibrating metal (default)
1. Cloth/tapestry
2. Cartoon
3. Retro
4. Wood
5. Flesh

## speed
Specifies which is the minimum absolute vertical speed (integer > 0) required by anything falling down on the trampoline to actually bounce (applies to player, monsters and grenades only). Below this value, the fallee lands normally without bouncing as on any regular floor (but takes no fall damage, if a player).

Give it the special -1 value to inhibit the bounce behavior. Only the "cushion effect" will then apply (the fact that the player landing on a trampoline never takes fall damage).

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
