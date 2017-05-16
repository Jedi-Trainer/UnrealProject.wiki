# PlayerControllerComponent #

PlayerControllerComponent is a base class for any component which models the behavior of an object the player is using as a controller IE a tool, a lightsaber, a menu pointer, a gun, etc. It is intended to be treated as an abstract class. 

The PlayerControllerComponent class is part of the [PlayerControllerManager](https://github.com/Jedi-Trainer/UnrealProject/wiki/PlayerControllerManagerComponent) system which was never implemented in Jedi Trainer but remains in our repository as an example of object oriented Unreal programming for future projects.

The distinction between the three public methods for controller inputs and the three protected methods for controller inputs is that the public methods can be overridden by a Blueprint class that extends this base class. The protected methods for controller inputs are intended to be implemented in C++ and are the default behavior for each of those methods unless overridden in a child class.

## Protected Methods ##

* onTriggerPressed() - Method called when the trigger is pressed.
* onGripPressed() - Method called when the grip button is pressed.
* onActiveControllerSet(bool isActive) - If isActive, enables this component's functionality and makes it visible. Else, disables this component's functionality and makes it invisible.

## Public Methods ##

* PressTrigger() - By default, calls onTriggerPressed(), but can be overridden by a Blueprint function.
* PressGrip() - By default, calls onGripPressed(), but can be overridden by a Blueprint function.
* SetActiveControllerSet(bool isActive) - By default, calls onActiveControllerSet(isActive), but can be overridden by a Blueprint function.