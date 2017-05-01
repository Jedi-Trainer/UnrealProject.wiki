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