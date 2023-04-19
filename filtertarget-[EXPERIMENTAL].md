filtertarget is the name of a new property now available on the following entities:
* func_door 
* func_door_secret 
* func_elvtr_button 
* func_plat 
* trigger_changelevel 
* trigger_changemusic 
* trigger_ladder 
* trigger_look 
* trigger_onlyregistered
* trigger_setgravity 
* trigger_setskill 
* trigger_take_weapon 
* trigger_trampoline 
* trigger_usekey
* trigger_wiremesh 

While it may look like an odd set of very disparate entities, they all share 2 characteristics:
* they react to being touched
* their touch behavior activates only if the internal CheckValidTouch function they all call says it's ok.

CheckValidTouch is the function having been enhanced, that's why all the entities listed above can theoretically take advantage of the improvement, even if it may make no sense at all or even possibly cause some crashes. So please keep in mind that you're mostly in uncharted/untested experimental territory, and that making a relevant use of the new feature is a matter of trials and errors and comes without any guarantee that what you imagined will be possible.

If filtertarget is left unspecified, the normal rules apply, nothing is changed. CheckValidTouch does its usual job consisting in checking a very limited and basic set of rules (like: Is the touching entity the player? Is their health greater than zero?) and if they're met, then the entity runs its touch behavior.

If filtertarget is set, it has to be set to the targetname of a trigger_filter. That trigger_filter should have no targets specified, and may have its 'include' property unset, which means that the filter will check the activator (ie the touching entity), although other uses involving a set 'include' can make sense too (cf. the "moving wiremesh" below). Thanks to the versatility of trigger_filter, you can change the usual checks by CheckValidTouch into more fancy ones: Is the touching entity a shambler? Is their targetname 'X'? If the test succeeds, then the entity runs its touch behavior. In that very specific context, trigger_filter is used as a facility for performing a custom check. It does not fire any target on its own in case of success but simply allows the original touch entity to go on. Hence no targets needing to be specified (if such targets would be specified they would be ignored anyway).

This game changer allows entities previously reacting only to the player touching them to now react to other touching entities, like monsters. A tested and fully working example was a monster grabbing the silver key and then opening the silver key door. This could lead to creative gameplay tricks like the key being out of reach of the player, requiring to lure the monster into grabbing it and opening the key for the player.
Another possible use case is to make a trigger_wiremesh active only if a certain condition (evaluated by the trigger_filter) is met: for example when the trigger_mesh is visually linked to a moving entity and the mesh is supposed to be usable only when the moving entity is in final position. It shall therefore react to the player touching it only if the moving part (targeted by the filter's include property) is in final state.