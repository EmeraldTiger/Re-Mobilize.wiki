In progs-dump 3.0, misc_modeltrain's rotation is an automatic calculation performed during a translation so that the model always faces the next path_corner. It was meant as a side-effect of a translation over which the mapper had no control.

In Re:Mobilize, in addition to the standard behavior, misc_modeltrain is also able to perform pure rotations around its origin (with no translation necessarily involved) following mapper's need by setting the destination path_corner's .angles property (to specify a relative angle by which misc_modeltrain is rotated, from its initial facing angle).

Path_corners' targets are fired with pure rotations as well.

Also, in Re:Mobilize trains are able to take damage and explode like func_breakables, provided the right settings are set.
For more details see that page: [Exploding trains](https://github.com/EmeraldTiger/Re-Mobilize/wiki/Exploding-trains)