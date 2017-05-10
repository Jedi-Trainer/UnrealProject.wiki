# VR_GameMode

VR_GameMode is a blueprint class which houses the main game logic of JediTrainer.

## Components ##
* DefaultSceneRoot

The game mode has no components.

## Functions ##

* ConstructionScript
* SpawnEndGame
* BindMenuRequest
* TopTenRoute
* BottomTenRoute
* NearbyRoute
* MakeMenuTransform
* IncrementDifficultyLevel

## Variables ##

* PlayerVRPawn: A reference to the player.
* Droid: A reference to the droid. The droid is spawned and controlled through the game mode.
* isPaused: A boolean representing whether or not the game is currently paused.
* PauseMenuWidget: A widget for the pause menu. During game it is out of reach and invisible.
* Saber: A reference to the lightsaber from the VR_pawn. (Should this be here?)
* 3DEndGameWidget: Endgame menu which includes the leaderboard.
* droidStarted: boolean representing whether or not the droid has begun movement.
* RequestHandler ([RequestHandler](https://github.com/Jedi-Trainer/UnrealProject/wiki/RequestHandler) reference): Instance of C++ actor class which handles requests to the web server.
* CONST_ENDGAME_MENU_HEIGHT: Float value to use to scale the endgame menu. Default 100.0
* CONST_PAUSE_MENU_HEIGHT: Float value to use to scale the pause menu. Default 250.0
* KeyboardWidget: Reference to the keyboard widget used for the end game menu. 
* DifficultyName: String to use when submitting scores for the difficulty selected. (Static difficulty levels are not implemented)
* EndGameMenuWidget: Reference to the 2D endgame menu widget received from the 3DEndGameWidget.
* CONST_ENDGAME_MENU_DISTANCE: Float distance to the menu. Default 200.0
* CONST_PAUSE_MENU_DISTANCE: Float distance to the pause menu. Default 250.0
* NewVar_0: ?
* level: integer. The current difficulty level

## Event Graph ##

