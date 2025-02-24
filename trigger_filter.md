# Implementation fix
The progs_dump 3.0 implementation was susceptible to give false positives and trigger its targets unduly in corner cases. It was fixed.

# Force check the player
Set the 'include' field to the hard-coded value 'player' to force the test against the player entity, no matter whether it's the activator or not.

# New operators

## % modulo
trigger_filter can now check a flag/float field against a modulus calculation. The cnt property is used to set up the modulus.

## != not equal
Valid for all types of fields

## !& bitwise AND returns false
Valid for floats and flags

# New float properties checks
trigger_filter can now check the following player fields to figure out their inventory of each ammo type and trigger refill or whatever if needed.
* ammo_shells
* ammo_nails
* ammo_rockets
* ammo_cells 

trigger_filter can also check an entity's maxbounce property. This integer property is incremented by 1 whenever the entity bounces, either because it's its natural behavior (grenade) or because it bounced on a trigger_trampoline (player, monster, grenade). In case you'd want to trigger things to happen depending on how many time something bounced...

Also supported: .frame property (notably useful to trigger something when a misc_model has accomplished an animation sequence).

# New string properties checks
* When targeting the "targetname" field, you can now optionally give shardvalue the value 2, 3 or 4 to filter targetname2, targetname3 or targetname4.
* When targeting the "target" field, you can now optionally give shardvalue the value 2, 3 or 4 to filter targetname2, targetname3 or targetname4, -1 or -2 to filter killtarget or killtarget2.

# New vector properties checks
trigger_filter can now check the following vector fields. The available checks are float checks only for the moment, so the vector's coordinate to check must first be chosen thanks to the shardvalue setting.
* origin
* angles
* velocity 

# Failed target
To make complex check sequences easier to set up, pain_target can be used to specify the targetname of an entity to trigger when the check fails. Trigger_filter then gains if/else abilities (which can be chained if needed).