Acts similarly to a frictionless surface like oil or ice, which can be used to accumulate speed for longer or higher jumps, or for deadly traps.
Active by default, it can be activated/deactivated at will by means of a pd3 **target_setstate** entity, to add some interactivity (e.g. a slippery ice crust is shot --> deactivate the splippery effect; oil is spread on the floor --> activate the splippery effect)

Usage: simply place the trigger over a piece of floor.

## speed
Multiplier for speed, affecting how much the player's velocity is affected. Recommended to keep at 1.

## sounds
* 0: Default (Oil)
* 1: Ice
* 2: Custom (noise to noise4 must then be set, even if to the same value)

## noise, noise2, noise3, noise4
Sound file for a custom 'sliding' sound. Plays randomly alongside the other "noises".