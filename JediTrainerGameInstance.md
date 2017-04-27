# JediTrainerGameInstance #

JediTrainerGameInstance is a C++ class that defines the game instance data. The game instance can be accessed globally and stores data which persists between levels.

## Public Properties ##
* int LightsaberColorIndex: Integer representing the user selected color of the blade.  As it is, 0 is green, 1 is purple, 2 is red, and 3 is blue.
* int Difficulty: Integer representing the difficulty level of the game. 0 represents 'Padawan', 1 is 'Knight', and 2 is 'Master'.