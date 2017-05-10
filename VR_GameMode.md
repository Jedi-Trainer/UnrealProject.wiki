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
* 

## Event Graph ##

