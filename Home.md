Welcome to the Re:Mobilize wiki! 🙂
 
# Introduction
Re:Mobilize is a mod by **EmeraldTiger**, with major development and coding support by **Inky**, for id software's classic 1996 FPS game Quake, built on top of dumptruck_ds's excellent progs_dump development kit (version 3.0). In addition to including all of the new features and changes present in progs_dump, Re:Mobilize brings them to a new level by improving them in various ways and offering brand new exclusive features in the very spirit of progs_dump.

But above all, Re:Mobilize's signature features are three new movement-based mechanics that unlock new possibilities for both players and mappers:
* [Trampolines](https://github.com/EmeraldTiger/Re-Mobilize/wiki/*Trampoline)
* [Wiremeshes](https://github.com/EmeraldTiger/Re-Mobilize/wiki/*Wiremesh)
* [Lightpanels](https://github.com/EmeraldTiger/Re-Mobilize/wiki/*Lightpanels)

In addition to the three aforementioned signature mechanics, Re:Mobilize makes one adjustment to standard Quake gameplay: Players will continue to take fall damage from extended heights, as with the regular game; however, if a fall would otherwise result in the player's death, the player will be left with 1 health instead. As a result, players can never die as a result of falls. This relatively minor change to gameplay was purposefully implemented to allow for large jumps in maps involving trampolines or lighthooks, which may unavoidably result in the player taking damage. Without this change to fall mechanics, a player with 5 or less health could find themselves in a situation where it would be impossible to progress, as doing so would require taking fatal damage.

List of maps with authors:

* Re:Mobilize HQ (start) by EmeraldTiger
* An Excursion to Carcosa (rm_carcosa) by Inky
* Directions (rm_directions) by Inky
* Beneath the Frozen Moon (rm_moon) by Tonhao
* Concrete Substratum (rm_substratum) by riktoi
* Echoes of Repercussion (rm_echoes) by iYago
* Peak Memory Usage (rm_peak) by Tonhao
* Ranger Dynamics (rm_dynamics) by EmeraldTiger
* RE:1M8 (rm_re1m8) by spootnik
* Swamps of Heretics (rm_heretics) by Heresy
* The Yawning Temple (rm_yawning) by DragonsForLunch
* Urn (rm_urn) by nickster
* Waterfront Citadel (rm_waterfront) by EmeraldTiger

# How to play/install
Re:Mobilize requires a full (non-demo), legally purchased copy of Quake® to run. You can buy Quake through one of the following platforms:
* [Steam](https://store.steampowered.com/app/2310/Quake/)
* [GOG](https://www.gog.com/en/game/quake_the_offering)

Additionally, Re:Mobilize requires a modern source port/engine that extends the original game's limits. Some of the maps shipped with Re:Mobilize may exceed the original 8192-unit size maximum in the original DOS release, WinQuake, and GLQuake. Furthermore, the nature of Re:Mobilize's gameplay means the player will be required to look directly or nearly directly upwards at some points (particularly when navigating using lighthooks). The original DOS release, WinQuake, and GLQuake do not support full pitch freedom, whereas most modern source ports do.

We recommend one of the following:
* Ironwail
* vkQuake
* Quakespasm
* FTE

Use other source ports at your own discretion.

Unzip the folder "rm1.0" into your main Quake folder (the one where your executable is located). Make a shortcut of your main Quake source port's executable ("ironwail.exe" for Ironwail, for example), right click on it and open its properties. In the "target" box, append the following to the end of the executable path:

`-game rm1.0`

You might also wish to rename the shortcut to "remobilize", "rm", or similar.

When you run the game through the shortcut you made it should automatically load the Re:Mobilize mod.

NOTE:

The lighthook is bound to mouse2 by default, however you can change this binding to something else if you wish. To do this, type in the following in the console:

`bind X +hook`

Where X is the desired key (e.g. A, B, C, mouse2, mouse3, etc.)

# How to make maps
Provided with Re:Mobilize is a .fgd file called remobilize.fgd, which can be loaded by any popular level editing program such as TrenchBroom. These will load the entity definitions for all three of the new mechanics. Also provided is a .wad file called rm_mechanics.wad, which includes the standard textures used by the mechanics. Once these are loaded, you will have the necessary tools to start building maps with these new mechanics.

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

* Absynthfactory
* belanhud
* damianminnie
* DrMaysta
* duckduckypony
* EVRetro
* firestorm185
* florianreichelt
* Imbumbec
* knova
* Matthew Goodheart
* Native_Cell
* newlocknew
* Patchen
* RHumphries
* soundholder
* soundmary
* speedenza
* tramppa34

Music used in the maps:
* An Excursion to Carcosa: "Deeper Outside, pt 1" by Verbum Mentis
* Beneath the Frozen Moon: Morph Music by Immorpher
* Concrete Substratum: Hydroscope by Gallery Six
* Directions: "Haunted Caverns" by Brian Estes (Arondight Studios)
* Echoes of Repercussion: N/A
* Peak Memory Usage: Morph Music by Immorpher
* Ranger Dynamics: Clipgate Suplex by PoolboyQ
* RE:1M8: N/A
* Re:Mobilize HQ: Violent Fluid by Jake "The Voice" Parr
* Swamps of Heretics: The Gatehouse by Kevin Schilder
* The Yawning Temple: N/A
* Urn: Urn by nickster/Jupiter Skydive
* Waterfront Citadel: Filthy Memories by dumptruck_ds

Textures Used:
* Re:Mobilize HQ: Tech Trimsheets by Makkon

All other testers:

* alexUnder
* BloodShot
* bmFbr
* cityy
* docjr5
* Dooplon
* DragonsForLunch
* Fairweather
* Greenwood
* Heresy
* iYago
* Makkon
* Mazu
* MittensForKittens
* nickster
* omni
* plaw
* PyroGXPilot
* riktoi
* Smilecythe
* spootnik
* themuffinman
* Tonhera_
* wiedo

If your name has been missed, please let me know. Thank you.