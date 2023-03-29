Trains in Re:Mobilize can behave like moving func_breakables and explode if taking enough damage.
All the fancy customization available for func_breakable is also available for func_train and misc_modeltrain, bringing those entities to a whole new level and opening very creative possibilities.

The trains' FGD definitions were not modified to include the full range of properties func_breakable has to avoid confusing mappers only interested in a classic train behavior with no additional breaking capability. So most options are "hidden" in TrenchBroom. The possible way of handling that is to
* first declare your entity as a func_breakable so that TrenchBroom shows all the properties you need to fiddle the exploding options.
* then turn the entity into a train to see the regular train properties.

By chance, func_breakables and trains don't share common properties which have the same name but a different meaning depending on whether you're a breakable or a train. There are TWO exceptions, tho, so just be careful about those 2:
* The sound made when exploding is .noise1 for func_breakable. Use .noise3 instead for trains because trains already use .noise1 as their moving sound.
* Breakables and trains both use .spawnflags, but with incompatible values. Exploding trains need both kinds so .spawnflags is kept for regular train stuff, and .visitflag is used for breaking options.

Ultimately, don't forget to check the 'Breakable' spawnflag (value 128) so that the settings are correctly taken into account and that the train will indeed be treated as a breakable one.