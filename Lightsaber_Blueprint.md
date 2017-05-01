# Lightsaber_Blueprint #

Lightsaber_Blueprint is a Blueprint_Actor class that models the behavior of the lightsaber. It is intended to be used as a child actor parented to the controller inside the VR player pawn.

## Components ##

* DefaultSceneRoot1 - Scene root
  * Hilt - Static mesh representing the hilt of the lightsaber.
  * Blade - Cylinder static mesh representing the blade of the lightsaber. Activation and deactivation of the blade is handled by changing the scale of the blade mesh. A special algorithmic lightsaber material is applied to the blade which has its emissive properties.
  * SwingRate - Sound to be played when the lightsaber is swung.
  * Pulse - Sound to be played on a loop while the lightsaber is active.

## Functions ##

* ChangeSaberColor() - Receives a String color name and adjusts the color. No longer in use.
* ChangeSaberColorByIndex() - Receives an integer color index and adjusts the blade color.

## Event Graph ##

### Variables ###

* CONST_START_SCALE - Vector size of the blade when fully deactivated. Normally 0, 0, 0
* CONST_END_SCALE - Vector size of the blade when fully activated.
* BladeOn - Boolean true when the blade is toggled on.
* Delta - Float change in the size of the blade per tick
* Alpha - Float alpha of interpolation between CONST_START_SCALE and CONST_END_SCALE
* CONST_DELTA - Constant float modifier of delta
* Dead - Boolean true when the player is dead.
* BaseSwingRate - Float velocity threshold before playing swing sound
* LastPosition - Vector
* VR_PawnTarget
* Blade_Color - Int current color of the blade
* isPaused - Boolean representing whether or not the blade is frozen.

### Events ###

* BeginPlay - Get the saber color from the game instance. Get a reference to the VR Pawn.
* Tick - If the saber is not paused and the delta is not 0, update the size of the blade. Otherwise, if the blade is on and the velocity exceeds the base swing rate, play a sound.
* Hit - If the object hit is a projectile, call the event handler to increment the score and set the projectile to isDeflected.
* TriggerPulled - If the player is not dead, call the event to toggle the saber and activate the controller rumble.
* UpdateBlade - Use interpolate the scale of the blade between CONST_START_RATE and CONST_END_RATE with an alpha value of Alpha. If the blade is fully on or off, update the appropriate values.
* ToggleSaber - Toggle the on state of the blade, bladeOn. Set an appropriate value of Delta as -1 * CONST_DELTA or 1 * CONST_DELTA. Play a lightsaber activation or deactivation sound.
* StartPulse - Start the lightsaber hum sound.
* StopPulse - Stop the lightsaber hum sound.
* DeactivateSaber - Toggle the saber off. Used for when the player dies.
* CheckDead - On death, fire the event to DeactivateSaber.
* PauseSaber - Freeze the saber on pause.
* UnpauseSaber - Unfreeze the saber.