This entity now supports spawnflag TRIGGER_CENTERPRINTALL like regular triggers.

# Buttons
A very classic setup (not specific to Re:Mobilize and dating back to the original Quake) consists in a trigger_counter targeted by buttons.
Ex.: buttons A, B and C target trigger_counter N.
In such a situation, always pay attention at setting each button's .wait property to -1, so that once pressed the button never returns.
Otherwise the same button could call the same trigger_counter several times and complete the sequence all by itself. Like A+A+A triggers a "Sequence completed!" and buttons B & C are never used. It feels awkward and buggy and gives the image of a bad mapper.

# Ordered counter [Re:Mobilize 1.1]
You can now make the order in which trigger_counter is called matter.
For this to happen, give the entities targeting trigger_counter an .aflag value telling the order in which they should be fired.  
Example (again with buttons A, B and C):  
* A.aflag is set to 2
* B.aflag is set to 1
* C.aflag is set to 3

Then trigger_counter N validates the sequence only if the buttons are pressed in the correct order B, then A then C. Any other order will fail.

Nota bene (1): If none of the entities targeting trigger_counter has an .aflag set, then the behavior is the vanilla one (unordered counter).

Nota bene (2): if the buttons are pressed in a wrong order, although they're set to wait|-1 (see above), they are automatically returned to initial state, ready for a new attempt. As soon as the sequence is correctly completed, the trigger_counter's targets are fired and the buttons don't return anymore, as usual.  
This nicety is hard-coded in Re:Mobilize for buttons only. There is no similar native bahavior for other kinds of triggering entities.

Nota bene (3): although this page elaborates on counters being targeted by buttons since it's a classic and easy-to-figure-out setup, you can have any type of entity targeting the counter and being given an .aflag value. Not all the entities targeting the counter must be of the same type, by the way.

Nota bene (4): usually you'll want the player to be able to figure out the right sequence eventually, and give them as many attempts as necessary. That's with that in mind that buttons are automatically returned in awaiting state after a failed attempt. But if instead of buttons you target the counter with monsters, they'll call it upon death. And since they can die only once there will be no second chance if they don't die in the expected order, which at worst might result in the player being softlocked. So keep away from such nonsensical setups.

## New properties
trigger_counter supports the following new properties:

| Property    | Description                                                  | Ordered only |
| ----------- | ------------------------------------------------------------ | :-----: |
| message     | Message when sequence completed                              |    N    |
| message2    | Message when sequence completed in the wrong order           |    Y    |
| pain_target | Target(s) to fire when sequence completed in the wrong order |    Y    |

Note: the "Ordered only" column tells whether the property is specific to ordered counters only.

## Partial order
If some (but not all) of the entities calling trigger_counter have an .aflag set, then the order is checked only for those.  
Ex. B.aflag is 2; A & C's aflag is unset.   
Then all that counts in terms of order is that B is the second button pressed. A+B+C and C+B+A are therefore correct sequences.
