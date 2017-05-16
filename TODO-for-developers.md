# TODO For Developers
* Find a way to initially check if the player is on the [Leaderboard](https://github.com/Jedi-Trainer/UnrealProject/wiki/Leaderboard). Right now the player is always on the leaderboard. This assumes there are a limited number of records in the database. Set the appropriate variable in [EndGameMenuWidget](https://github.com/Jedi-Trainer/UnrealProject/wiki/EndGameMenuWidget).
* Change Score system to an array or dictionary. Right now it is just 10 text widgets.
* Replace the current [Lightsaber_Blueprint](https://github.com/Jedi-Trainer/UnrealProject/wiki/Lightsaber_Blueprint) actor class with [PlayerControllerManagerComponent](https://github.com/Jedi-Trainer/UnrealProject/wiki/PlayerControllerManagerComponent) , an unimplemented C++ controller that supports one or more different types of controller. The VR_Pawn will have an instance of the PlayerControllerManagerComponent, which will manage the menu pointer, lightsaber, and any other controllers which may be added (blaster, force, double bladed lightsaber, etc)
* Make the lightsaber hurt the player when they hit themselves with it.
* Make the player name textbox focus on open and keep focus when using space or underscore.
* Add clear text button to keyboard.
* Make DEL actually use the backspace function once Unreal fixes the bug (hopefully in version 4.16+).
* Add particle trail behind lightsaber (the swoosh effect).
* No explosion when projectile hits body and make a sound. Make projectile a C++ class to do this.
* [Droid](https://github.com/Jedi-Trainer/UnrealProject/wiki/Droid_BP) should spawn in front of player.
* Change the MediaPlaylist object to be a simple MediaPlayer object in the [MovieScreen](https://github.com/Jedi-Trainer/UnrealProject/wiki/MovieScreen) Blueprint class. 
* When health hits 5, go down one difficulty level. (This would need to be tested to see if it improved or detracted from the overall experience)
