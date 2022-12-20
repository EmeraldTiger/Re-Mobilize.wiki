Welcome to the Re:Mobilize wiki! 🙂
 
# Introduction
Re:Mobilize is a mod by **EmeraldTiger**, with major development and coding support by **Inky**, for id software's classic 1996 FPS game Quake, built on top of dumptruck_ds's excellent progs_dump development kit (version 3.0). In addition to including all of the new features and changes present in progs_dump, Re:Mobilize brings them to a new level by improving them in various ways and offering brand new exclusive features in the very spirit of progs_dump.

But above all, Re:Mobilize's signature features are three new movement-based mechanics that unlock new possibilities for both players and mappers:
* [Trampolines](https://github.com/EmeraldTiger/Re-Mobilize/wiki/Trampoline)
* [Wiremeshes](https://github.com/EmeraldTiger/Re-Mobilize/wiki/Wiremesh)
* [Lightpanels](https://github.com/EmeraldTiger/Re-Mobilize/wiki/Lightpanel)

# Fall Damage
In addition to the three aforementioned signature mechanics, Re:Mobilize makes one adjustment to standard Quake gameplay: Players will continue to take fall damage from extended heights, as with the regular game; however, if a fall would otherwise result in the player's death, the player will be left with 1 health instead. As a result, players can never die as a result of falls. This relatively minor change to gameplay was purposefully implemented to allow for large jumps in maps involving trampolines or lighthooks, which may unavoidably result in the player taking damage. Without this change to fall mechanics, a player with 5 or less health could find themselves in a situation where it would be impossible to progress, as doing so would require taking fatal damage.

# Getting started
Provided with Re:Mobilize is a .fgd file called remobilize.fgd, which can be loaded by any popular level editing program such as TrenchBroom. These will load the entity definitions for all three of the new mechanics. Also provided is a .wad file called rm_mechanics.wad, which includes the standard textures used by the mechanics. Once these are loaded, you will have the necessary tools to start building maps with these new mechanics.

# Showcase maps
As of this time of writing, Re:Mobilize comes with 6 maps:

## Concrete Substratum (rm_substratum)
This close-quarters map by riktoi features several creative uses of the mechanics.

![image](https://user-images.githubusercontent.com/8624534/199641664-e3b8ec5a-c8e6-4d12-83b4-4c0f6d1b08f0.png)

## Examples (examples)
A simply-textured map intended for level designers to study to learn how to effectively use the new mechanics in different situations.

![image](https://user-images.githubusercontent.com/72394209/199231370-b3ef2f3d-9296-4460-a819-5d7c5fd11e9c.png)

## Inventory (inventory)
A map designed to demonstrate Inky's Puzzle Items HUD feature for use with progs_dump's custom keys.

![image](https://user-images.githubusercontent.com/8624534/208552594-4d2ce910-bdfe-40ff-968c-4938b3b6ae70.png)


## Settings (settings)
A map designed to show how the different settings mentioned in the previous section affect the functionality of the mechanics.

![image](https://user-images.githubusercontent.com/72394209/199231313-bc129ee9-2477-47aa-8e7b-b6a988de0694.png)

## Ranger Dynamics (rm_dynamics)
Intended to teach players how to use the new mechanics, showing off various ways in which they can be creatively utilized in level design.

![image](https://user-images.githubusercontent.com/72394209/199231274-364e63f2-cb31-47b6-9cd7-a3eedc0f0b25.png)

## Waterfront Citadel (rm_waterfront_a1)
A challenging medieval map in which your wise usage of the mechanics can make the difference between life or death.

![image](https://user-images.githubusercontent.com/8624534/208626385-1cff8108-b54c-4f51-9797-3cc65a9127c0.png)

The .map source files are provided with the installation for level designers to study.

# Credits

**id software** for Quake

**dumptruck_ds** for progs_dump & the progs_dump ladder code, used as a base for the wiremesh.

**Inky** for various suggestions/improvements to the mechanics, including custom sound support and alternative textures, additional features to progs_dump 3.0, and major development support/assistance.

**Rogue Software** for the grappling hook code from Dissolution of Eternity, used as a base for the lighthook/lightpanel.

**Grue** for providing support and assistance in the very early stages of the mod's development.

**Inky** for various suggestions/improvements to the mechanics, including custom sound support and alternative textures, and for the additional features to progs_dump 3.0.

**Grue**, **dumptruck_ds** and **flecked** for additional support prior to the first development release.

**Eber150** for providing sound files for the medieval/runic lighthook.

Various sounds from freesounds.org, from the following people:

* belanhud
* damianminnie
* DrMaysta
* duckduckypony
* EVRetro
* firestorm185
* florianreichelt
* Imbumbec
* knova
* Native_Cell
* Patchen
* RHumphries
* soundholder
* soundmary
* speedenza
* tramppa34

All other testers:

* alexUnder
* BloodShot
* cityy
* Dooplon
* DragonsForLunch
* Heresy
* iYago
* Mazu
* MittensForKittens
* nickster
* omni
* plaw
* riktoi
* Smilecythe
* spootnik
* themuffinman
* Tonhera_
* wiedo

If your name has been missed, please let me know. Thank you.