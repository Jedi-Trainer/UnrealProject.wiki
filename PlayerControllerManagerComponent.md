# PlayerControllerManagerComponent #

PlayerControllerManagerComponent is a component intended to be attached to a player's right or left controller which supports pause menu controls and a modular controller switching system. This class was never fully implemented in JediTrainer but remains as an example of object oriented Unreal programming for future projects.

## Public Methods ##
* PressTrigger() - Pulls the trigger on the currently active controller mode.
* PressGrip() - Presses the grip button on the currently active controller mode.
* SetMenuMode(bool isMenu) - Sets whether or not to use the menu controller

## Public Properties ##

* *menuControllerComponent - Pointer to a [PlayerControllerComponent](https://github.com/Jedi-Trainer/UnrealProject/wiki/PlayerControllerComponent) object to be activated when the player pauses the game. This property is public because it will need to be assigned through Blueprints.

## Private Properties ##

* *heldObjectControllerComponent - Pointer to a [PlayerControllerComponent](https://github.com/Jedi-Trainer/UnrealProject/wiki/PlayerControllerComponent) object representing the tool or weapon that the player is holding, IE the lightsaber. It is referred to as 'held object' to distinguish it from the menu controller or from a controller mode innate to the player, such as using the force or picking up and dropping objects.
* *currentControllerComponent - Pointer to the currently active controller. It will be either the held object controller or the menu controller or, if added, a controller representing the force or the player's ability to grab objects.