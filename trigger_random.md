Coming straight from [Inky's memorable **Church of the Unholy** must-play Quake mod](https://www.youtube.com/watch?v=kJ9LreBqdOE), this new trigger randomly triggers only one of its targets.

Suppose you have N entities and want to only trigger one of them randomly. Then give them all the same targetname, and put that targetname in trigger_random's target property. Don't use target2-target4: they are processed like normal, so they're ALL triggered each time trigger_random is used.

Eligible target entities are only those which are not inactive and whose targetname property matches trigger_random's target property.
Entities whose targetname2, targetname3 or targetname4 matches trigger_random's target property are not taken into account.
If trigger_random has target2, target3, target4, killtarget or killtarget2, those are treated like usual targets and are all fired each time trigger_random is used.

Use spawnflag 1-Consume to "consume" the triggered target and keep it from being chosen again the next time if trigger_random is used again.
The triggered entity is discarded from the choice list by having its entity state set to inactive.
If you want to it to return to the choice list later on, simply reactivate it by means of target_setstate.

You can adjust how likely a target will be fired by giving it a .impulse (it's its "weight", in terms of probabilities).
If at least 1 target has an impulse, the others should have one too (defaulting to 1 anyway if not set).
So in order to get every target the same chance of being chosen, give them no .impulse and they'll all be 1.

Example: 3 targets of impulse respectively 3, 2 and 1 --> Total cumulated impulse is 6 so the 1st target will have half chances to be chosen, the 2nd 1/3 chances and the third 1/6 chances.

### pain_target
Use this property to specify target(s) to fire when no entity whose targetname matches self.target was found.
Useful once all the random targets were consumed.
Also interesting with only 1 random target (which is not so random anymore since its probability is 1): if the target exists then it's fired, otherwise pain_target is fired. It can be extremely useful even out of "random" scenarios to trigger actions depending on a target existing or not in the map.