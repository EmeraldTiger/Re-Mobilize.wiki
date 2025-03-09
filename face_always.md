This new property is susceptible to be set on any entity but is meant for point entities having a model.

# Value "1"
If set to "1", this property gives the model the ability to always face the player, like sprites with a 'VP Parallel Oriented' orientation do.

This is the behavior of the lightpanel's tracer which always faces the player no matter the angle at which it's looked at.

This is also the behavior of the Custom keys HUD inventory models (unless they have the 'Rotate' flag checked, which is directly handled by the game engine and takes the precedence).

# Value "2"
If face_always is set to "2", the model always faces the player in a z-unaware mode, like sprites with a 'VP Parallel Upright' orientation do (eg. sprites in Doom). That is: the model constantly adapts its angles to face the player's horizontal direction, while keeping a fixed pitch of 0.

# Value "3"
With this value, the entity doesn't faces the player but faces away instead, turning its back to the player to face the exact same direction as them.

It can be useful sometimes when the baked facing direction of a model would need to be inverted and you don't want to bother editing the model itself.