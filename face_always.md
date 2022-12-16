This new property is susceptible to be set on any entity but is meant for point entities having a model. If set to "1", this property gives the model the ability to always face the player, like sprites with a 'VP Parallel Oriented' orientation do.

This is the behavior of the lightpanel's tracer which always faces the player no matter the angle at which it's looked at.

This is also the behavior of the Custom keys HUD inventory models (unless they have the 'Rotate' flag checked, which is directly handled by the game engine and takes the precedence).

If face_always is set to "2", this property gives the model the ability to always face the player in a z-unaware mode, like sprites with a 'VP Parallel Upright' orientation do (eg. sprites in Doom). That is: the model with constantly adapt its angles to face the player's horizontal direction, while keeping its pitch to 0.