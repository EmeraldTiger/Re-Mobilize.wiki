func_playerclip is a passive brush entity which is solid to the player only. Monsters can see and walk through it.

Essentially meant for allowing the use of monsters like fiends or shamblers in narrow spaces where the player wouldn't expect them: make the archways as func_playerclips and the monsters' hitboxes won't bump so awkwardly in the geometry.
The outcome is pretty spectacular and tense (see how the fiend in [Church of the Unholy](https://www.moddb.com/mods/church-of-the-unholy)'s low vaulted undergrounds works damn well).

An alternative in that type of use case can be [reducing the monsters' hitbox](https://github.com/EmeraldTiger/Re-Mobilize/wiki/Custom-monster-hitbox), while it might be slightly more noticeable, depending on the setting.

⚠ This entity (and the similar func_playernoclip) seems not to be properly supported by certain engines. There are some plans to fix it (or to remove it completely if no fix can be found) so use at your own risk!