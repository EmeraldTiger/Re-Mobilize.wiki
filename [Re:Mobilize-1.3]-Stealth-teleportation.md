
		//If the destination is not a point entity as usual but a brush entity, then the teleportation automatically occurs in stealth mode,
		//ignoring most of the usual teleportaion shennanigans:
		//- no particle fog at origin or destination
		//- no change in the player's facing angle & velocity
		
		//NB: If the destination entity is a trigger_once, it removes itself after the first time so the teleportation may occur only once,
		//or even never if the player happens to touch it even before it has occured!

		//The destination point is located at the exact same distance from the destination's center of gravity as the distance between the player and teleporter's center of gravity when they touch it
		//so that player is relatively at the same place before/after regarding the teleporter/destination entity
		vector destpoint = (t.absmax+t.absmin)*0.5 + other.origin - (self.absmax+self.absmin)*0.5;

		//Telefragging still occurs for mere safety reasons, but if anything would be telefragging the illusion would vanish, so better make sure the destination area is safe.
		spawn_tdeath(destpoint, other);
		
		// move the player and lock him down for a little while
		if (!other.health)
		{
			other.origin = destpoint;
			other.velocity = (v_forward * other.velocity_x) + (v_forward * other.velocity_y);
			return;
		}
