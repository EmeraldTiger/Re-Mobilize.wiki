The regular monster_chthon boss now comes with a few customization options.

### Health

The number of lightning shots required to kill Chthon can now be forced by the mapper: put the desired number of required shots in the monster's .health property. This setting overrides the defaut hardcoded behavior consisting in 1 shot for Easy skill and 3 shots for the other skills. Unlike the default behavior, the value set in .health does not care about the player's skill and applies no matter the skill.

### Lightning elevation

For some weird reason, the vanilla position of the lightning fired between the electrodes is 16 units BELOW them, so that the lightning never has a chance to visually connect to the electrodes. Now you can override this 16 units thing by setting the desired value in the .lip property.
* If the value is 0 or unset, the standard 16 will apply.
* If you want the lightning to match the electrodes bottom, put an almost-zero value like 0.001 (so that the game does not think is zero and takes 16).
* If you want the lightning to be higher than the electrodes bottom, put a negative value.
* Put a value > 16 if you want the lightning to be even more below (who'd want to do that???)