# 3DEndGameMenuWidget
3DEndGameMenuWidget is a blueprint Actor class that contains the EndGameMenuWidget so that it can be displayed in a 3D space. Draw Size: 1900x1075. It is scaled down to 0.2.

## Set Score
Sets a score on the leaderboard at a given index. There are 10 scores, so if the index > 9 or < 0, it will do nothing. This is called from [VR_GameMode](https://github.com/Jedi-Trainer/UnrealProject/wiki/VR_GameMode) when it receives the scores from the server.

## Set Player Index
Passes the player index from [VR_GameMode](https://github.com/Jedi-Trainer/UnrealProject/wiki/VR_GameMode) to EndGameMenuWidget(https://github.com/Jedi-Trainer/UnrealProject/wiki/EndGameMenuWidget). This is used to change the color of the player's score.
