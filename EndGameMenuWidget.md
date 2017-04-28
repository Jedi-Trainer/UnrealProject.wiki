# EndGameMenuWidget
EndGameMenuWidget is the menu that is shown to the player after they die. It contains the leaderboard and allows the player to save their score.

## Designer Tab
The menu is arranged similarly to the main [MenuWidget](https://github.com/Jedi-Trainer/UnrealProject/wiki/MenuWidget). The layout is based off Vertical Boxes on a Canvas Panel.

## Graph Tab
### Event Graph
The Event Graph is similar to the [MainMenu](https://github.com/Jedi-Trainer/UnrealProject/wiki/MenuWidget) Event Graphs in that it has OnPressed events for each button and sets the visibility of Vertical Boxes depending on where the user is in the menu.
Notable events:
* **Event Construct:** this sets the isOnLeaderboard variable depending on [function that determines whether player is on leaderboard], and then sets the visibility of the Save button accordingly (if the player didn't make the leaderboard, they can't save their score).
* **OnPressed(ToggleButton):** this calls SetToggleText to change the button text accordingly, and SetLeaderboard to change the leaderboard accordingly. See below for a description of how the toggle button works.
* **OnPressed(SaveButton):** this sets the visibility of boxes accordingly, and calls the SpawnKeyboardDispatcher to spawn the keyboard. This is bound in [VR_GameMode](https://github.com/Jedi-Trainer/UnrealProject/wiki/VR_GameMode).
* **OnPressed(SavePanelSaveButton):** This grabs the text from the PlayerName Text object and calls the PostNameDispatcher to post the name to the database. This is bound in [VR_GameMode](https://github.com/Jedi-Trainer/UnrealProject/wiki/VR_GameMode).
* **OnTextChanged(PlayerNameText):** this checks the text in the PlayerName Text object after every character is entered, gets the substring, and sets it to a certain length. This prevents the player from entering huge strings. To change the max length, change the GetSubstring node Length parameter.

## Menu Sections and Buttons
### Main Section
#### Save Score
Sends the player to the Save Section (see below). This button will disappear if the player has already saved their score.

#### Toggle Button
The toggle button is dependent on two things:
1. If the player has made the leaderboard.
   * If so, the button will display "Top Ten All Time" and allow the player to see the top ten scores of all time.
   * If not, the button will display "Bottom Ten All Time" and allow the player to see the lowest ten scores on the leaderboard.
2. If the player has already pressed the toggle button.
   * If so, the button will display "Your Score" and allow the player to see their score and the scores around them. The menu defaults to this display, which is why one of the two options above will be shown on the button at first.

#### Restart
Restarts the game without going back to the main menu.

#### Quit to Main Menu
Opens the [Main Menu](https://github.com/Jedi-Trainer/UnrealProject/wiki/MainMenu-Level) level.

### Save Section
In the save section, the player will be presented with a text box and a keyboard. The player can type their name into the box and then save it to the leaderboard.

***NOTE: As of this writing, the player must select the text box before using the keyboard. This is a bug and may be fixed upon final release, in which case, if you are reading this, we forgot to update the documentation. Sorry, Professor Adams.***

#### Save Score
Saves the score to the leaderboard (see the "Graph" section for details).

#### Cancel
Returns to the main section without saving the score.