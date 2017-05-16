# MenuControllerComponent #

MenuControllerComponent is a Blueprint component class that models the player's pointer on the pause menu. It extends the C++ class [PlayerControllerComponent](https://github.com/Jedi-Trainer/UnrealProject/wiki/PlayerControllerComponent). 

MenuControllerComponent needs to be a Blueprint class rather than a C++ class because it has a sub-component WidgetInteractionComponent object that can only be instantiated in Blueprints.

The MenuControllerComponent class is part of the [PlayerControllerManager](https://github.com/Jedi-Trainer/UnrealProject/wiki/PlayerControllerManagerComponent) system which was never implemented in Jedi Trainer but remains in our repository as an example of object oriented Unreal programming for future projects.

MenuControllerComponent and [PlayerControllerComponent](https://github.com/Jedi-Trainer/UnrealProject/wiki/PlayerControllerComponent) are an example of how a Blueprint class can be derived from a C++ class.