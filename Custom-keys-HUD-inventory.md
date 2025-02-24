In progs_dump 3.0 when the player picked up a custom key, they have no visual indication the key was added to their inventory since custom keys are a progs_dump 3.0 addition for which, by definition, there is no dedicated slot in Quake's vanilla HUD.
In Re:Mobilize, a new floating HUD allows the player to keep track of the custom keys they're holding.

![image](https://user-images.githubusercontent.com/72394209/207376852-0be26094-7fe4-4ecf-955d-18e6db5bf4e3.png)


# Appearance conditions
It will never show up in maps containing no custom keys.

In maps containing custom keys, it will become available starting from the moment the player has picked up a custom key for the first time. Invisible by default, not to block the view during the normal game, it shows up when the user presses the HOOK key they've defined and disappears when the key is released.

Since the key used is the same as for latching on a lightpanel, if a lightpanel is aimed at the moment the HOOK key is pressed, the mechanics activation takes the precedence over the HUD display.

The other situation when the HUD won't respond to the HOOK key is when the player's sight line is less than 250 units (if they are looking at a close wall, for example). Indeed, the HUD is not really a HUD like the vanilla one. To be supported by any engine, it is not developed in CSQC but consists in entities spawned in the world at a distance of 250 units in front of the player. Anything closer would therefore hide them. Depending on the scenery layout, it is pretty easy to see that happen (eg. walls "eating" parts of the HUD). To check their inventory, the player would therefore better choose an open place rather than a cramped corridor.

![image](https://user-images.githubusercontent.com/72394209/207376997-60acd145-e8b2-4e4d-8a9a-9074c2e93392.png)

# Limitations
In addition to the "wall eating HUD" issue described above, there are a few additional limitations:

1. The HUD can display up to 5 custom keys at the same time. If your map is designed in such a way that a 6th key might be picked up whereas the HUD inventory is already full, that key will NEVER show up in the HUD inventory, even if slots are freed later on by using the corresponding keys. So it's important to design your map in such a way that the custom keys inventory will never contain more than 5 custom keys simultaneously. Game-wise it would work (under the hood the player is able to hold up to 23 custom keys) but since the HUD inventory can't follow, it would be visually inconsistent. So better don't.

2. As its name suggests, the custom keys HUD inventory applies to custom keys only: the good old silver and gold keys are not concerned, as they already appear in Quake's standard HUD. Good news: that means they won't occupy 2 of the (only) 5 available slots!

# HUD title
By default the HUD title is a vanilla looking copper plate reading "Puzzle items". This wording was preferred over "Custom keys" as item_key_custom entities can use any kind of model and look like anything, not compulsorily like keys.

Yet, in case you don't like it, you can customize the HUD title by giving the path of a replacement sprite in the world.mdl_head property.

# HUD model
There are 2 methods.
## Built-in method
The easy method consists in using the same model for the pick-up in game and for its representation in the HUD. If you go that way, you don't have anything special to do since it's the default.

Yet, in case several items are in the player's inventory, they might not be well aligned if their model's origin is not visually aligned on their bounding box's center of gravity. To remedy to that annoyance, you can either use an external model editor like qME to edit all your items' models to be centered in their bounding boxes, or you can use the item_key_custom entity's view_ofs vector property. view_ofs will be applied as an offset to re-center the model visually in the HUD, while not affecting the entity's model position in game. The vector components are X forward, Y sideways, Z upward.

![image](https://user-images.githubusercontent.com/72394209/207377235-124acf7f-95df-4372-8e3f-1a5376ebe5bc.png)

In the picture above, you can see how the mask's origin is sensibly shifted upwards in-game, compared to the two others. The view_ofs property allows to apply a correction so that in the HUD it's looking even with its neighbors (cf. at the top of the page).

## Custom method
A pickup generally has a spinning model. Although looking nice in the HUD, such a model has a slight drawback: the spinning is engine-controlled and enforces the model's orientation in the 3D space. That's fine when you're looking at the model approximately at eye level. But if you look high up or far down, the model is seen respectively from below of from above, which may look odd in the HUD, especially considering the HUD title plate and captions will keep facing the player.

When using a custom model for the HUD, the model is automatically flagged as "face_always", which remedies to this annoyance. Of course it works only if the custom model is not a spinning one too!

Other reasons for wanting an alternate model for the HUD may be because the in-game model is too large to be suitable, or because you prefer a greyscale or sepia version, or even a sprite to convey a 2D HUD feeling.

Put the path of your custom model or sprite in the item_key_custom entity's mdl_head property.

# HUD caption
Like in Quake's vanilla HUD, you can consider that the item's visual in the HUD is a sufficient reminder for the player. But unlike the good old silver and gold keys known by generations of player for ages, a custom key or puzzle item of yours won't be so universal and familiar, so a caption with its name may be a nice touch and possibly hint at where it's needed.

Although looking like text, a caption must unfortunately be a sprite so that it can be carefully positioned on screen under its corresponding model (unlike text which is always either centered or put in the upper left part of the player's screen).

Put the path of the caption sprite in the item_key_custom entity's mdl_body property.

For how to not-too-painfully make such captions, read the tutorial below by Inky.

## How to make a caption sprite
Here is my personal method. It's not necessarily the best or the only one, but it allowed to make the captions in this page's screenshots within minutes.

The key idea is that texts in Quake (in-game centered messages, console messages, etc.) are not written in a real font but are made of little square pictures (each representing a single character) put one after each other in a row.

I use the Quake conchars at scale 1/2 as the chars source:

![image](https://user-images.githubusercontent.com/72394209/207578323-ffeb8f5c-a4df-4205-9032-12bd8529e639.png)

Each character there is 8x8 pixels. Since it's not easy to figure out how the space is divided in 8x8 units due to many black pixels, in Paintshop I added a 8x8 semi-transparent chessboard layer on top of the char table:

![image](https://user-images.githubusercontent.com/72394209/207580752-7724ad50-d609-4818-89b8-07fee698534e.png)

In Paintshop my active layer is the one underneath (where I select each square) but the superimposed chessboard helps me not to accidentally select pixels belonging to the neighbor square:

![image](https://user-images.githubusercontent.com/72394209/207580801-54bd8e27-3473-414b-8156-c1bc7a33f066.png)

I copy/paste each letter forming the caption on my template caption picture which has a fixed size. This predefined size is the same for all captions, so I'm sure they'll all look even in game.

![image](https://user-images.githubusercontent.com/72394209/207579967-572df176-9b91-43b8-ac59-61a68bd393a0.png)

For the screenshots at the top of this page I chose a size of 56x24 pixels, which corresponds to 3 rows of 7 chars. That is not many so my captions would better not be too verbose! You can of course opt for bigger captions, as long as they don't overlap on each other due to the distance between them. This distance is 70 units default, but you can change it by setting the worldspan's **distance ** property, to allow for wider captions with longer words.

![image](https://user-images.githubusercontent.com/72394209/207582262-20c4555a-f61d-47dd-955d-8d6d93a40da0.png)

Once the words are formed and centered, I turn all the black pixels to pink thanks to Paintshop's 'Color Replacer'. Pink is not a color in Quake. I had to edit the picture palette specifically to use it, and I assigned it to the palette index #255. Pixels with this palette index will be transparent in game. If I would leave them black, Paintshop (which is a general purpose gfx editor unknowing of Quake's tricks) would likely assign them to the first black palette index which is 0 (used by Quake for opaque pitch black pixels). Even if the picture is saved with a pink background due to the palette change, Quake will ignore the picture's palette and use its own palette. So no matter the actual color, if the index is correct everything is fine.

In the screenshot above, you can also notice that I turned all the fullbright pixels (last 2 palette rows) to a shiny light green which is not a normal Quake color either. That's a trick I always use to be sure I won't accidentally use any fullbrights color when doing some gfx work. They would instantly jump at my face!

Now it's time to turn the picture into a game asset. I open the image file with Fimg and save it right away as a sprite by simply giving it the .spr extension (that's the magic of the "Supported" option), then I close Fimg.

![image](https://user-images.githubusercontent.com/72394209/207597588-56475a2c-f813-4fcd-8f95-84203268f01b.png)

Then I reopen the sprite with Fimg. This time some metadata have appeared in the 'File Properties' box. The one I'm interested in is 'Orientation'. By default it's set to 'VP Parallel Upright' which correspond to how sprites look in Doom: their yaw is automatically adjusted in the 3D world so that they always face the player, yet you can see them from above of from below and they are deformed accordingly. This option might be suitable if you use spinning models in your HUD since the models and their captions will have a matching orientation. Personally I favor the 'VP Parallel Oriented' option: the sprite will always face the player, including pitch-wise, which guarantees the best caption legibility under any angle (since the caption will be angle-immune).

![image](https://user-images.githubusercontent.com/72394209/207585636-5bc7c0d7-15f1-4932-8a9e-07047e8f57a5.png)

A second option has to be checked: in the 'Frame Properties' box, the 'Origin X' should be center (that is set to half of the sprite's width), and the 'Origin Y' set to 0.

![image](https://user-images.githubusercontent.com/72394209/207586106-ceb87d1a-9491-4dd3-bc5f-aba1bf35a45c.png)

The 'Origin Mode' button is also a good way to get a visual feedback on where the sprite origin is. For the sake of harmony, all caption sprites in your map should be top centered as in the screenshot.

## Getting wilder
Since a caption is a sprite, that is a picture, you are not forced to follow the guidelines above meant to get a "vanilla" look and feel. You may as well use any fancy font of your own, graphics, or even a 3D mdl file. Technically a HUD item is made of one model or sprite on top of another one. It allows for some freedom to make experiences...

# Inventory empty
From Re:Mobilize 1.3, a sprite reading 'Inventory empty' is displayed below the HUD title when there is currently no puzzle item in the player's inventory. This sprite can be replaced by a custom one set in worldspan's `mdl_body`.