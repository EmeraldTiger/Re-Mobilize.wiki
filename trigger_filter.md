The progs_dump 3.0 implementation was susceptible to give false positives and trigger its targets unduly in corner cases. It was fixed.

trigger_filter can now check the player's ammo_shells, ammo_nails, ammo_rockets and ammo_cells fields to figure out their inventory of each ammo type and trigger refill or whatever if needed.

trigger_filter can also check an entity's maxbounce property. This integer property is incremented by 1 whenever the entity bounces, either because it's its natural behavior (grenade) or because it bounced on a trigger_trampoline (player, monster, grenade). In case you'd want to trigger things to happen depending on how many time something bounced...

Also supported: .frame property (notably useful to trigger something when a misc_model has accomplished an animation sequence).
