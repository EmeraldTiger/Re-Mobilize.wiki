A brush entity introduced in Re:Mobilize 1.2, trigger_magnet allows you to create specialized areas in which a constant force is applied to the player and other applicable entities while inside its boundaries. This has several use cases:

* As implied by the entity's name, this can be used for magnet-like objects or surfaces, useful in industrial/tech settings where large metal objects are being moved around.

* Rotating fans. Previously, these entities would use trigger_push, which resulted in an abrupt change in velocity upon entering and which would remain constant upon the entire journey. With trigger_magnet, the force tapers with distance, resulting in a much-more natural looking result compared to the old method.

* Localized antigravity areas. Trigger_setgravity would have been used to accomplish this task in the past, but trigger_magnet can affect more than just players and monsters (see below) and has more flexible settings. It also avoids the problems with touching brushes that are cautioned against with trigger_setgravity in the pd3 manual, because the force is applied in real-time while inside the brush, as opposed to changing a value only upon transition into the brush.

* Traps such as black holes, sucking fans, or space/air vacuums.

![magnets1](https://github.com/EmeraldTiger/Re-Mobilize/assets/8624534/9eeb00b8-4a9c-4e73-af18-f657c0960d21)
_A repulsive point magnet in the magnets example map. The red dot indicates the location of the info_notnull (inside of the blue cube), and the yellow arrows indicate the direction of force. The trigger_magnet's boundary lies within the yellow-floored area, and has no effect outside of it._

Trigger_magnet requires a target in order to function, and it should be an info_notnull entity. The target defines the point from which the force originates. As soon as an applicable entity enters inside of the trigger_magnet's volume, they become subject to the forces relative to their position in relation to the target. By default, trigger_magnet is point-based, meaning the force originates from an infinitesimally small point in space in all directions. "impulse" sets the amount of force to apply. For point magnets, positive values repulse, negative values attract.

Magnets affect players, monsters (unless the "no monsters" spawnflag is set), weapon projectiles, and item pickups. Hitscan weapons like the shotguns or the thunderbolt are unaffected.

Magnets can also be planar, meaning the force originates from an infinitely large, invisible plane rather than a point. In this case, both "mangle" and "target" must be set. "Mangle" defines the orientation of the plane, i.e. which direction to apply the force. "target" no longer defines a singular point from where the force originates, but rather is a reference point that should be coplanar with the origin plane. Furthermore, since the force's direction is explicitly specified, force does not need to be negative for attractive planar magnets; simply specify a mangle that pulls the player towards the plane.

![magnets2](https://github.com/EmeraldTiger/Re-Mobilize/assets/8624534/03efc9cf-2070-414a-9e86-30483e99d284)
_A planar repulsive magnet. Again, the yellow arrow indicates the direction of force. The green lines indicate the infinitely large plane that the magnetic force originates from. The red dot is coplanar to the plane represented by the green lines. If the red dot were moved forward or backward (away from or towards the direction of the arrow), it would move the plane with it, but moving the dot up, down, left, or right would leave the plane's location unchanged._

By default, magnets apply their force quadratically; as the player gets closer, the force exerted upon the player increases. By setting the "linear" spawnflag, the force will be applied at a constant rate regardless of distance.

The "killradius" option lets you specify a radius around this entity in which any other entities that are less than (killradius) units away are killed/deleted.

Magnets can also be given targetnames and be turned on/off. The "start off" spawnflag disables magnets until they are enabled by a trigger.

Attractors should be used with caution as they can softlock the player if they have no way to escape. Visible, activated lighthook panels are good for escaping attractors as hooking completely overrides the magnet's pull. Alternatively, you can remove the mathematical singularity by adding a constant ''dampening'' value via the 'wait' key, and set it high enough so that the player can reasonably escape the pull with just standard walking speed. Or just kill them once they reach the center with "killradius".

# Spawnflags
## Start Off
The magnet must be switched on.
## Linear
Don't square the force; force is applied at a constant rate.
## No monsters
Don't affect monsters.
## No items
Don't affect pickups.