# MenuGameMode
## Event Graph
The MenuGameMode spawns the [MainMenu3D](https://github.com/Jedi-Trainer/UnrealProject/wiki/MainMenu3D) actor in front of the player using a similar technique to the MakeMenuTransform method in [VR_GameMode](https://github.com/Jedi-Trainer/UnrealProject/wiki/VR_GameMode).

There is a delay before the GameMode gets the VRPawn, which allows the pawn to be created. Otherwise, it could not get a reference to the forward vector.

MenuGameMode also sets [MenuVRPawn](https://github.com/Jedi-Trainer/UnrealProject/wiki/MenuVRPawn) as the player for the [MainMenu](https://github.com/Jedi-Trainer/UnrealProject/wiki/MainMenu-Level) level.