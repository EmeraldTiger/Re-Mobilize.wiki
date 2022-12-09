progs_dump 3.0 handles misc_model's state through 2 properties (.state and .estate) susceptible to mess up each other.
The way the state checks were performed could lead to behavior inconsistencies, notably animations meant to be in awaiting state would be run ahead of time.

This could be experienced with a misc_model spawnflagged as 'Only once' and 'Start hidden'. The settings were handled in .state whereas the think function checked .estate only. So .state was basically ignored and the animation was run right away while the model was still invisible (due to 'Start hidden') and when the model was triggered to appear, it was stuck on its last frame since the animation had been run already (and would never be run again due to 'Only once'), instead of starting its animation upon appearance.

Be that as it may, this is now fixed in Re:Mobilize.


