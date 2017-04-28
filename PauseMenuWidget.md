# PauseMenuWidget
PauseMenuWidget is a UMG blueprint class for the in-game pause menu.

## Designer tab
Pause Menu is a simple vertical box with three self-explanatory buttons.

## Graph tab
The OnPressed events for the buttons are as follows:

***For a complete description of OnPressed, see [MenuWidget](https://github.com/Jedi-Trainer/UnrealProject/wiki/MenuWidget).***

### Resume
Gets the [VR_GameMode](https://github.com/Jedi-Trainer/UnrealProject/wiki/VR_GameMode) from the current game state and calls its Unpause function, which starts the game up again.

### Restart
Gets the current level name and calls the Open Level node on that name, which effectively re-opens and restarts the level.

### Exit to Main Menu
Calls the Open Level node on the [Main Menu](https://github.com/Jedi-Trainer/UnrealProject/wiki/MainMenu-Level), which sends the player to that level.
