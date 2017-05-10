# VR_GameMode

VR_GameMode is a blueprint class which houses the main game logic of JediTrainer. The way events are bound to dispatchers of spawned actors showed how the event graph can be used to facilitate communication between actors.

## Components ##
* DefaultSceneRoot

The game mode has no components.

## Functions ##

* SpawnEndGame(): Function called to bring up the end game menu.
Pause the VR Pawn and the droid. Set the menu transform to face the player. Turn the menu on. Get the scores from the RequestHandler and pass them into the End Game Menu widget.
* BindMenuRequest(): Binds route functions to end game menu dispatchers.
* TopTenRoute(): Call the RequestHandler to execute a GET request to the top ten route.
* BottomTenRoute(): Call the RequestHandler to execute a GET request to the bottom ten route.
* NearbyRoute(): Call the RequestHandler to execute a GET request to the nearby route.
* MakeMenuTransform(Height Factor, Distance Factor): Takes two float values for the scale of the menu. Computes a transform for the menu using the player's location and rotation to ensure the menu is facing the player.
* IncrementDifficultyLevel(): Function called to increase the difficulty level. Plays a sound, then increments the difficulty level and recalculates droid variables as functions of the difficulty. This function should be called once at the start of the game to set the initial variables, which also means that level should be initialized to 0.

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

* BeginPlay: VR_GameMode has an unusually long begin play event. It spawns the actors for the menu and the droid and binds all relevant event handlers for anything which needs to be handled through the gamemode class.
* OnUserEnterString: Event bound to EndGameMenuWidget PostNameDispatcher. Has a username string as a parameter. It takes the user data from the end game menu and fires a Post request through the RequestHandler.
* OnCreateKeyboard: Event bound to SpawnKeyboardDispatcher in End Game Menu Widget. Places the keyboard in front of the end game menu widget.
* ReceiveScores: Event bound to ReceivedScoreRecordsEvent in RequestHandler. It gets the records out of the RequestHandler and passes them into the 3DEndGameWidget.
* OnScoreChanged: Event bound to OnScoredChanged (event dispatcher) in VR Pawn. When the score is changed, check if the score is a multiple of 15 and if it is, increment the level and adjust the appropriate variables.
* MotionController(R) TRigger: Event which handles trigger input from the controller. It starts the droid movement and fires the trigger in VRPawn.
* MotionController(R) Grip: Event which handles grip input from the controller. It calls a function in VRPawn.
* MotionController(R) Shoulder: Event which handles should button input from the controller. It pauses and unpauses the game.
* Pause: Event fired when the game is paused.
* Unpause