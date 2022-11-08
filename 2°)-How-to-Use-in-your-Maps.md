Provided with Re:Mobilize is a .fgd file called remobilize.fgd, which can be loaded by any popular level editing program such as TrenchBroom. These will load the entity definitions for all three of the new mechanics. Also provided is a .wad file called rm_mechanics.wad, which includes the standard textures used by the mechanics. Once these are loaded, you will have the necessary tools to start building maps with these new mechanics. 

NOTE: The following screenshots were taken in TrenchBroom, but will apply just as well to any other editor you may use.

# Creating Trampolines

![image](https://user-images.githubusercontent.com/72394209/199228643-1934fb36-6269-4df2-9124-45ababe4ed14.png)

The trampoline is composed of two parts: a trigger brush called trigger_trampoline, and a func_wall using any texture prefixed with {lattice from the rm_mechanics wad; the trigger brush provides the actual functionality, while the func_wall is for visual presentation. Use brushes with skip on all sides except the top which uses the {lattice-prefixed texture, and turn it into a func_wall brush to enable transparency. Afterwards, create trigger_trampoline brushes that encompass the floorspace of the func_wall you just created, but which extend out about 32 units from the top surface of the func_wall. The additional height here may cause the trigger_trampoline brush to be slightly taller than the floor around it. This is necessary as due to the way movement calculations are done in Quake, it is possible for a trampoline not to launch the player if the brush is too thin. 32 units above the actual trampoline surface is enough to prevent this bug from happening, while also still appearing correct - if the brush is too tall then the player will clearly appear to be bouncing in mid-air, but at a moderately short height, this will not be noticeable. You may also want to make the outer perimeter of the trigger_trampoline brush not entirely cover the func_wall, but leave a 16-unit clearance on all sides, as if it is all the way out then players might end up bouncing on the very edges next to the trampoline, rather than the trampoline itself.

# Creating Wiremeshes

![image](https://user-images.githubusercontent.com/72394209/199228702-080a56b7-a8a5-4a66-99d8-2c8016db0b68.png)

Much like trampolines, wiremeshes come in two parts: the trigger_wiremesh brush, and the func_wall brush that, like with trampolines, uses a texture prefixed with {lattice, with skip on all non-visible sides. The trigger_wiremesh should likewise cover the surface area of the func_wall, with a 4 or 8-unit thickness extending from the surface of the func_wall.

Due to engine limitations, non-axial wiremeshes - ones made of non-cubic brushes and/or ones rotated at angles that are not multiples of 90 - will not behave as expected; instead, a bounding box will be created to surround the extents of the brush. However, it is still possible to create non-axial wiremeshes (and even curved ones) that function as intended by placing multiple trigger_wiremesh brushes in a staircase pattern approximating the desired angle.

# Creating Lightpanels

![image](https://user-images.githubusercontent.com/72394209/199228751-deaadb65-b9f4-48c3-8eb5-c3be8eaf1904.png)

Unlike the other two mechanics, lightpanels are a func_ entity rather than a trigger_ entity; in this case, the func_hook. The func_hook should be textured with a texture starting with +0hook_; do not use any of the other hook textures in the wad. It should be placed in such a way that only one face of the lightpanel is visible, so carve out a space for it and place the brush inside of it. For added effect, place a colored light source next to the lightpanel to make it appear as if it is giving off light, with the color matching the texture chosen. Make sure to also set the "style" key to match the color of the lightpanel as well. The entity is coded to be enabled by default if no targetname is assigned to it, so despite appearing disabled in the editor, it will be displayed with the animated grid texture in-game. If a targetname is assigned to a func_hook, the entity will be disabled in-game until something triggers it; if you do this and are adding a light the light source should start off and be triggered alongside the lightpanel.