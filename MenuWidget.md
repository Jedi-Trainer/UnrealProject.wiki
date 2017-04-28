# MenuWidget
MenuWidget is a UMG blueprint that contains the layout and the logic of the Main Menu.

## Layout
The menu is arranged by Vertical Boxes on a Canvas Panel. Each section of the menu has its own Vertical Box which contains Text and Buttons. This allows each box to be visible or invisible depending on where the player is in the menu. The only exception to this is the Current Map label, which is just a text box.

## Menu Sections
### Main
Main is the home screen of the menu. It contains the main gameplay buttons, such as Play, Settings, and Help. 

#### Play
When the player presses the Play button, the MenuWidget calls the OpenLevel node and passes the LevelName variable to that node. 

#### Settings (see below)

#### Help
Help displays the instructions and controls for the game.

#### Exit 
Quits the game by calling the Quit Game node. 

### Settings
The settings button will display the Settings Vertical Box, which has the options for the player.

#### Difficulty
Difficulty is not yet implemented.

#### Choose Map
Choose Map allows the player to pick a new area in which to play. The LevelName variable is set upon clicking one of the buttons, and this is passed to the OpenLevel node when the user presses Play.

#### Lightsaber Color
Lightsaber Color allows the player to pick a different lightsaber color. When a color button is pressed, the [JediTrainerGameInstance](https://github.com/Jedi-Trainer/UnrealProject/wiki/JediTrainerGameInstance) will store the chosen color and then set it later on in the [Lightsaber_Blueprint](https://github.com/Jedi-Trainer/UnrealProject/wiki/Lightsaber_Blueprint).  

#### Credits
A thank-you page.  