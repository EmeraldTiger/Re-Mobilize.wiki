This trigger changes its target's skin.

While not reserved for this sole use, it notably allows to add specific skin-related abilities to monsters without having to change their code, as described below.

# Pain skin
You can make monsters feature a damaged skin below a certain amount of health (or indicate boss phases).

Since taking damage doesn't natively trigger anything, the trick consists in bathing the fight arena (or even full map) in a trigger_everything targeting a first trigger_filter to react to only the monster classname you want. That filters points to a second filter checking the health level then only targeting trigger_changeskin.

Although this events chain is very indirect, the memory of the monster at the origin of it is kept in a QuakeC variable called "activator". So you must set trigger_changeskin's target to the special value "activator" (which is handled as a special case and doesn't correspond to any entity having the string value "activator" as its targetname).

# Death skin
You can make monsters feature a special skin once dead. It may notably be useful for monsters featuring fullbright pixels: they can dim once dead, like a light switching off.

This use case is more easy than then pain skin one, since monsters can natively fire targets upon death. When they do so, they are referenced in the QuakeC code in a special variable called "other". So you must set trigger_changeskin's target to the special value "other" (which is handled as a special case and doesn't correspond to any entity having the string value "other" as its targetname).