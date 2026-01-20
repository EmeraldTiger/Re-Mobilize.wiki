This brush entity defines a volume inside which rain or snow is falling.

By adjusting the particle count, color and speed, you can decently mimic snow, rain, dust, fire sparks, upwards magic bubbling, etc.

If the brush is oriented (i.e. has its angles property set, materialized in TrenchBroom by the white triangle inside the brush) it indicates in which direction the particles are pushed by the wind. Only the x y angles coordinates are taken into account for the wind. angles_z is ignored.

The snow can be switched on/off by means of a target_setstate targetting it.

## angles
Wind direction (x y 0).

Defaults to '0 0 0' (no wind, particle falling vertically).

## color
Quake palette color index for the particles, in the [0-255] range.

Defaults to 13 (white-ish).

## count
Fall density (number of flakes spawning each time the entity's think function is called).

Defaults to 50.

## delay
Fall pacing (how many seconds between each call to the entity's think function).

Defauts to 0.05.

## speed
Vertical fall speed. The higher the closer to rain fall. Negative speed make the particles falls upward.

Defaults to 2.
