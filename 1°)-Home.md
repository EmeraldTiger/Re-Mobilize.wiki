# Introduction
Re:Mobilize is a mod by **EmeraldTiger** for id software's classic 1996 FPS game Quake, built on top of dumptruck_ds's excellent progs_dump development kit (version 3.0). In addition to including all of the new features and changes present in progs_dump, Re:Mobilize adds three new movement-based mechanics that unlock new possibilities for both players and mappers. These mechanics are as follows:

# Getting started
Provided with Re:Mobilize is a .fgd file called remobilize.fgd, which can be loaded by any popular level editing program such as TrenchBroom. These will load the entity definitions for all three of the new mechanics. Also provided is a .wad file called rm_mechanics.wad, which includes the standard textures used by the mechanics. Once these are loaded, you will have the necessary tools to start building maps with these new mechanics.

# Wiremeshes

![image](https://user-images.githubusercontent.com/72394209/199227950-b75288b1-4b55-4f84-9bc2-555f7e82039a.png)

Visually, these appear identical to trampolines, but instead of being on the floor, wiremeshes are always found on either walls or ceilings, making their purpose clear from context. They provide full freedom to move across walls and even ceilings in all directions. Moving across a wiremesh is as simple as using the jump button while your view angle faces the wiremesh. To detach from a wiremesh, simply look away from the surface you're holding onto and press jump to release yourself.

# Lightpanels and Lighthooks

![image](https://user-images.githubusercontent.com/72394209/199228011-94955950-422c-4da6-adbb-588d8aa21867.png)

These glowing panels have a distinctive pattern. In base-themed maps they look like glowing grids, whereas in medieval and runic maps they take the appearance of glowing runes. Whenever the player sees a lightpanel, they can latch onto it and propel themselves towards it simply by looking at any point on the surface of the panel and holding the hook button (default binding RMB/Right Mouse Button). When the player looks at a lightpanel, a large red indicator will appear on the screen, showing where the lighthook beam will fire. Unlike many standard grappling hooks seen in other mods, lighthooks instantly attach to their target, so there is no need to wait for the hook to travel; however, the player will still move toward the panel at a finite speed while being pulled. At any time, the player can detach from a lightpanel by releasing the hook button. Some lightpanels are disabled at first and must be enabled by triggers.

# Fall Damage
In addition to the three aforementioned mechanics, Re:Mobilize makes one adjustment to standard Quake gameplay: Players will continue to take fall damage from extended heights, as with the regular game; however, if a fall would otherwise result in the player's death, the player will be left with 1 health instead. As a result, players can never die as a result of falls. This relatively minor change to gameplay was purposefully implemented to allow for large jumps in maps involving trampolines or lighthooks, which may unavoidably result in the player taking damage. Without this change to fall mechanics, a player with 5 or less health could find themselves in a situation where it would be impossible to progress, as doing so would require taking fatal damage.