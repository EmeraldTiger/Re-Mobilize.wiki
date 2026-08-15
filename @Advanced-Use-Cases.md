This page covers more advanced and/or unconventional uses of the Re:Mobilize mechanics. Many of these were discovered by various level designers working on the mod, and they often involve combining the mechanics with other entities to create interesting interactions or puzzles.

It is recommended you read about the [basic use considerations](https://github.com/EmeraldTiger/Re-Mobilize/wiki/*Building-maps-for-Re:Mobilize:-design-considerations) for the three mechanics first. Also note that the following examples reference real use cases from the actual Re:Mobilize maps, so __spoilers ahead__!

# Disabling/Enabling Trampolines
<img src="https://user-images.githubusercontent.com/8624534/235543958-743958c0-0845-4511-950f-df72be1659d6.png" width="600">
<img src="https://user-images.githubusercontent.com/8624534/235543954-3886921a-0d6a-4955-80f8-5e1daaab1169.png" width="600">

Because the bounciness of trampolines is an inherent property of their material, it makes no logical sense to directly turn them on/off like with lightpanels. However, if you need to prevent a trampoline from being used, you can easily do so with moving brushes, like func_doors, which are triggered to move in and out of place. In the above example, <strong>Tonhao's</strong> map <em>Peak Memory Usage</em> has a trampoline initially blocked off with a set of brushes protruding through the holes in the grating. The switch on the bottom left side retracts the brushes, granting access to the trampoline.

<img src="https://user-images.githubusercontent.com/8624534/235544501-a45646e7-ba2a-4bbd-8316-bcb3623ca8ac.png" width="600">
<img src="https://user-images.githubusercontent.com/8624534/235544498-1fefb076-e0f0-4fcb-830c-c8b83535349d.png" width="600">

The reverse can also be done to intentionally restrict where the player can move as the level progresses and force certain paths. Pictured above is <strong>nickster's</strong> <em>Urn</em>, where a trampoline that is initially fully usable is blocked off later on as the player presses a switch, forcing the player to use a pair of lightpanels instead to get across.

# Disabling/Enabling Wiremeshes
<img src="https://user-images.githubusercontent.com/8624534/235546800-e42cf051-09b4-4f08-b45d-48e33203e0a2.png" width="600">

In a very similar manner to trampolines, you can "disable" wiremeshes by blocking them off. In <strong>Tonhao's</strong> <em>Beneath the Frozen Moon</em>, spikes are used to block off the vines before they recede into the wall later as the player progresses.

# Shooter-Guarded Wiremeshes
<img src="https://user-images.githubusercontent.com/8624534/235547372-f42b938a-b497-4b3a-ae8c-32f9de30777c.png" width="600">
<img src="https://user-images.githubusercontent.com/8624534/235547380-ba68e210-980c-4d4a-9796-204c20e3f9cf.png" width="600">

trap_shooter entities work great with wiremeshes to create timed movement/platforming sections. Pictured above are <strong>riktoi's</strong> <em>Concrete Substratum</em> and <strong>Tonhao's</strong> <em>Peak Memory Usage</em>, both using laser shooters as obstacles to players traversing the wiremesh. Though not pictured, nail, rocket, and lightning shooters work just fine too. Grenades may be interesting in tight spaces where the bouncing of the projectile may pose a threat.

# Timed Waveform Wiremeshes
<img src="https://user-images.githubusercontent.com/8624534/235547152-97882577-1544-4438-bc13-865609e099b2.png" width="600">
<img src="https://user-images.githubusercontent.com/8624534/235547155-2ac211ae-48dc-4c40-a04a-fe5ae80417b2.png" width="600">

A significantly more involved setup involves creating a wiremesh that is blocked off periodically by a "wave" of blocking brushes following a regular pattern. In <strong>Tonhao's</strong> <em>Peak Memory Usage</em> and <em>Beneath the Frozen Moon</em>, this is used to create interesting obstacles that also look really cool. The player must carefully watch the waveform, and ideally latch on right after one wave passes, so the next wave is as far behind the player as possible, giving them the maximum amount of time to get to the other side.

Either the speed at which the "wave" travels or the speed at which the player climbs across the wiremesh can be changed to fine-tune the difficulty of these sections. If the wave is faster than the player can climb the wiremesh, it should either be possible to get to the other side between two waves without being caught by either, or there should be "breather" platforms to temporarily land on as waves catch up to the player behind them.

# One-Way Lighthook Trap
<img src="https://user-images.githubusercontent.com/8624534/235547526-0d8828a5-001a-4684-9dbb-2ff4eb520a87.png" width="600">

In <strong>riktoi's</strong> <em>Concrete Substratum</em>, there is a lightpanel directly above the player's head in a narrow water tube. Once the player reaches the top, they'll find a trapdoor closing off access to where they just came from - smack dab in the middle of a bunch of monsters (leading to the next section quite naturally).

# Arena
<img src="https://user-images.githubusercontent.com/8624534/235547566-aae0c579-a829-4aea-a269-0ebfc59c048e.png" width="600">

Still in <strong>riktoi's</strong> <em>Concrete Substratum</em>, right after the lighthook trap, the player finds themselves in a large room with many monsters. Luckily, there is a Quad Damage to provide the player with a much better chance of survival. More interestingly, though, is that the various mechanics are found scattered throughout the room. While some lightpanels above are needed to access a switch, other lightpanels, as well as the wiremeshes/trampolines, are not strictly necessary for progression. However, you can use them to increase your mobility while fighting enemies and make yourself a more difficult target, something that those who have watched the trailer will probably remember towards the end. These action-packed sections demonstrate how the mechanics can be more than just a tool to get from point A to point B - they can be a useful asset for combat as well.

# Severed Lighthook Trap
<img src="https://user-images.githubusercontent.com/8624534/235547657-42fef79a-568e-4908-8e95-794eb0225697.png" width="600">
<img src="https://user-images.githubusercontent.com/8624534/235547655-c7c46bff-265d-48fe-a6f5-4226f3903700.png" width="600">

In <strong>EmeraldTiger's</strong> <em>Waterfront Citadel</em>, the player will come up to a room with a lightpanel in clear sight above a rather suspicious-looking floor. They'd be right to be wary, too, because part-way through the hook, a trap door cuts off the beam of light pulling the player while the floor beneath them recedes, plunging them into a watery pit filled with zombies! A great way to add tension for players, making them question their surroundings and forcing them into combat situations in creative ways.

# Timed Lighthook
<img src="https://user-images.githubusercontent.com/8624534/235547687-6c5a609f-027d-42ac-959e-170ff82530f6.png" width="600">

Also in <strong>EmeraldTiger's</strong> <em>Waterfront Citadel</em>, there is a lightpanel that is triggered by a nearby switch - nothing too unusual, we've seen those before - but this one in particular is timed such that it is only active temporarily before shutting off again. It isn't difficult by any means to use; it is enabled long enough to allow the player to comfortably perform a hook swing to the vines on the other side.

Why use such a setup then? By putting the lightpanel on a timer, it forces the player to use the hook from the location where they activated it. Had the panel stayed on permanently afterwards, the player could miss their swing, but still be able to reach the vines by hooking again from the water below, removing the need to actually perform the swing proper from the ledge. Timed lightpanels, then, help enforce the intent of the level designer when lighthooks are used and only one specific angle of approach is desired, since lightpanels are usable from any angle by virtue of their functionality.

# Ceiling Buttons and Trampolines

<img src="https://user-images.githubusercontent.com/8624534/244639252-c184bb7d-8583-4070-bc33-9e8a442f34c1.png" width="600">

In <strong>spootnik's</strong> <em>RE:1M8</em>, a trampoline is placed in such a way that a player from above can fall onto it and hit a button on the ceiling. For this to work, the ceiling the button is attached to should be lower (height-wise) than the place the player initially falls from.

# Shooting Puzzles with Mechanics

<img src="https://user-images.githubusercontent.com/8624534/244643265-b68c43b0-5055-4dbb-8a25-ef01a74d92f9.png" width="600">

<strong>iYago's</strong> <em>Echoes of Repercussion</em> features multiple sections in which the player must use the mechanics while also firing at shootable buttons. In the above-pictured puzzle, the player must fire at switches on the wall to retract barriers between the columns, which allows the player to get to the key on the other side via trampoline without hitting their head.

# Shooters Aiming at Lightpanels

<img src="https://user-images.githubusercontent.com/8624534/244644987-9b9fc1ed-086c-40fe-9c58-422ed8b79777.png" width="600">
<img src="https://user-images.githubusercontent.com/8624534/244645064-8104a835-04c3-4e6b-8d97-ce75a08fa038.png" width="600">

The aim-only spawnflag of func_hooks can be leveraged to make use of their aiming mechanics in alternative ways. In <strong>Inky's</strong> <em>An Excursion to Carcosa</em>, this is done to allow the player to aim at a breakable window when using a turret.

# "3D" Wiremeshes

<img src="https://user-images.githubusercontent.com/8624534/244647270-3a789896-591d-42e0-9497-e8a73bc1b556.png" width="600">

Technically, wiremeshes are a 3D volume that can be moved inside of freely in all directions. In their intended usage, the brush is made intentionally thin to give the impression of walking on walls or ceilings. However, you can make more voluminous "wiremeshes" that act very similar to free-standing liquids. Here, in <strong>Inky's</strong> <em>An Excursion to Carcosa</em>, the glowing white column is encompassed by a thick trigger_wiremesh volume.
