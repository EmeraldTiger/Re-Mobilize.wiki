Progs_dump 3.0's breakable entities func_fall2 and func_breakable explode in debris using the hard-coded "progs/debris.mdl" asset. For func_fall2 it is not customizable at all. For func_breakable it is, but as soon as you go for custom debris models, there's a lot more you have to customize as well. There is no intermediate mode where you can rely on the basic native behavior (which is easy to set up), while having only the debris model be customized.
Re:Mobilize remedies this by letting you provide a custom mdl_debris property to either func_fall2 or func_breakable. If not set, then the default "progs/debris.mdl" applies. Note that your custom model may have several skins. If so, the skin number is specified through the entity's style property.

Skins are the main reason for this addition. The way func_breakable works in progs_dump 3.0 is simple and efficient, and usually the default "progs/debris.mdl" does the job fine (except maybe for certain types of materials like glass for which big chunks could feel out of place). But it has only 32 available skins (which is the maximum a model can hold for technical reasons), and while it may sound like a lot, it actually means very few. It is very likely that you'll run into a situation where none of the preset skins will suitably match your breakable wall texture. Then set up a model of your own in the mdl_debris property. It can even be the same model as "progs/debris.mdl", simply with a new custom skin, or set of (up to 32) skins.

Note that, unlike progs_dump 3.0, custom debris models can also have several skins (also use the func_breakable's style property to choose which one).

In addition to skin, another visual imrovement is that, no matter if they're custom or standard, the debris models in Re:Mobilize take the alpha value of the func_fall2 or func_breakable entity they come from. So a breakable translucent window will have accordingly translucent chunks bouncing away.

When bouncing, debris may emit a specific bouncing sound by setting the func_breakable's snd_hit property (path to custom wav file).

Independently, they can now also (optionally) hurt on touch thanks to setting the func_breakable's dmg_take property (amount of damage).
If so, they may or may not damage adjacent func_breakables for cascading destruction (new "Cascading destruction" spawnflag).