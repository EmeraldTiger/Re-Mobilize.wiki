This section covers the various ways you can use the Re:Mobilize mechanics to create interesting situations. This list is not meant to be exhaustive and as time goes on there will surely be new setups discovered by mappers; use your imagination and think outside the box!

To make the most of this page, make sure to read each mechanics' dedicated page first:
* [Trampolines](https://github.com/EmeraldTiger/Re-Mobilize/wiki/*Trampoline)
* [Wiremeshes](https://github.com/EmeraldTiger/Re-Mobilize/wiki/*Wiremesh)
* [Lightpanels](https://github.com/EmeraldTiger/Re-Mobilize/wiki/*Lightpanels)

# Trampolines
Much of the value of trampolines comes from their reusability. Ideally, you should aim to have a trampoline be usable at least twice in a map from different angles and/or elevations. One approach is to have the player arrive at a trampoline from a lower elevation to cross a gap, then have the player return to the trampoline at a higher point from which they can jump another, higher gap that would not have been possible from the lower point.

![image](https://user-images.githubusercontent.com/72394209/199229978-120fe179-8534-4a80-8d04-3f2698ddd568.png)

Ranger Dynamics demonstrates this in the red laser room - the player must initially use a trampoline to jump over to a button that deactivates the red lasers. Once the player has climbed up to the top, they must use that same trampoline to jump over to a ledge that's blocked off on the other side by a set of crates. Here, a "criss-cross" pattern can be observed, where the player travels in one direction on their first pass, and then on the second pass their movement is not only higher, but also mirrored, from their previous jump.

# Wiremeshes
Wiremeshes are very versatile and can simplify a lot of level design setups that make heavy use of the Z-axis. Instead of using a bunch of cumbersome stairs or ledges to allow the player to travel from one point to another, wiremeshes can compactify the layout and reduce clutter. Going back to the red laser room, there are two sets of L-shaped wiremeshes which the player uses to reach the top platform. While it would have also been possible to replace these wiremeshes with some stairs or small hopping platforms, it would not be nearly as smooth - or as fun - to navigate! This area also demonstrates how a player can jump onto a wiremesh from across a small gap instead of having to walk up to it, which is necessary to access the second, higher wiremesh.

When changing from one angle to another on a wiremesh, the player can either perform an "inward", right-angle turn, or an "outward", 270-degree angle turn. The former is the most common and the easier of the two to execute, as the player can see exactly where they're going and transitioning from one mesh to the other is fast and seamless. On the other hand, an outward turn is trickier, as the other side will not be visible to the player until they are in the process of making the turn, and because there is an open space surrounding the turn as opposed to walls in the inward turn, the player can fall off if they are not careful, so they must approach them slowly and with caution. The last wiremesh section in Ranger Dynamics shows off an outward turn, with a message warning the player about how to navigate them; face and move into the walls as much as possible while turning.

![image](https://user-images.githubusercontent.com/72394209/199229837-3aca061e-3615-47e7-93d5-82ec60e204ba.png)
![image](https://user-images.githubusercontent.com/72394209/199229918-aacccddf-ba13-4f7a-9138-e674a9555f93.png)

Try to keep outward turns to a minimum, as too many of them can slow down the pace of your map dramatically and annoy players. However, a few strategically placed outward turns can open up level design possibilities that aren't possible with inward turns, in addition to adding tension to the gameplay.

Buttons and other triggers can also be creatively utilized with wiremeshes to create pseudo-antigravity puzzles. In the last wiremesh section of Ranger Dynamics, after the player makes an outward turn, they are confronted with a locked door, which must be opened by a button at the opposite end of a ceiling wiremesh. The player must press the button while holding onto the mesh. Furthermore, once the button is pushed, an Enforcer appears from the door to ambush the player while they are still latched on, adding a high degree of tension.

![image](https://user-images.githubusercontent.com/72394209/199229784-aa4a56b3-c97b-49d9-ab2b-10732f9e9b30.png)

# Lighthook Panels
One important thing to keep in mind about the lighthook is that it has infinite range; no matter how far the player is from the panel, they can still latch onto it so as long as it is visible. Furthermore, the angle of approach does not matter either; a lighthook can latch to a panel from the side where only a small portion of the surface is visible, just as easily as from the front.

While this makes lighthooks versatile and intuitive to use, it also means maps must be designed carefully to consider their impact on progression. You should make creative use of level geometry to intentionally obscure lighthook panels from the player's view until they reach the point in the map at which the level designer intends for the player to use them. One easy way to accomplish this is to place a lighthook panel on the floor of a higher platform - this panel will never be visible from below, but once the player reaches it from above, it can be seen and used. You should try testing your map multiple times and attempt to view the panel from unintended directions or vantage points to ensure that players can't exploit them to perform shortcuts you didn't forsee.

![image](https://user-images.githubusercontent.com/72394209/199229743-74207c8b-d9bf-4605-a6f7-9cf77750ddfe.png)

If you need a lighthook placed in a spot where it would trivialize progression if used early, but cannot obscure it through level geometry, then another alternative is to have it disabled by default until a player turns it on with a trigger. In Ranger Dynamics, one such lighthook panel can be seen on the highest balcony, right above where the player first enters the outdoor area. Due to the openness of the area, there isn't really a good way to "hide" this panel from the player, but there is a switch on a ledge just across from the panel that activates it when pressed. The nice thing about this setup is that it acts as a sort of "checkpoint": once you complete the intended route the first time and activate the lighthook panel, you can just use that instead of having to take the long way around if you need to backtrack.

![image](https://user-images.githubusercontent.com/72394209/199229702-9a71a2b3-de64-4a4b-b990-21cafd7bb589.png)

Even if the lighthook's destination is at a point you intended for your player to go to, keep in mind that momentum and air control exist in Quake too, and if the player detaches the lighthook at any point they maintain their velocity and can steer themselves in mid-air to reach points the level designer didn't anticipate. If the execution of such a jump is difficult enough, it may be kept as an option for speedrunners, but if it can be pulled off casually then the progression of your map will be compromised.

That being said, the conservation of momentum can be taken advantage of to create lighthook sections that rely on it for progression. In Ranger Dynamics, in the cargo ship room, there is a small square lighthook panel on the ceiling. The destination of the panel itself goes nowhere useful and staying hooked the whole time will just leave the player hanging over the ship, where they will be forced to go back up. However, by intentionally releasing the lighthook mid-swing, the player can propel themselves toward a ledge on the other side that would normally be inaccessible.

![image](https://user-images.githubusercontent.com/72394209/199229634-f6a3f20b-83da-4dec-bac4-dd77611e0be7.png)

# Combinations of Mechanics
While each of the mechanics are great on their own, you can create even more exciting gameplay setups by using them together!

## Trampolines and Wiremeshes
You can have the player use a trampoline to bounce onto a wiremesh on the opposite side of a room that is out-of-reach otherwise. You can also have a wiremesh that takes the player to a high enough elevation that they can detach from it onto a trampoline below and get enough momentum to reach a high ledge.

## Trampolines and Lighthook Panels
You can combine the momentum gained from lighthook to provide the player with enough speed to make a big trampoline jump; this is used to cinematic effect in the cargo ship room in Ranger Dynamics; after the player initially crosses to the ledge with the first use of the lighthook, they use it again and detach mid-air to fall to the trampoline and make a leap over the crates on the other side. You can also use trampolines to have the player get enough height to see and latch onto a lighthook panel that would not be visible from lower angles.

![image](https://user-images.githubusercontent.com/72394209/199229577-094a253b-6180-45d1-b1f5-82bcd55384f4.png)

## Wiremeshes and Lighthook Panels
Much like with trampolines, you can have players use the momentum from a lighthook swing to reach a normally inaccessible wiremesh. Lighthook panels can be used while on a wiremesh as well, so you can have the player reach one point with the wiremesh, which then immediately requires the player to latch onto a lighthook panel across a large gap.