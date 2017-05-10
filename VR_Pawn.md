# VR_Pawn

## Components

* SteamVRChaperone
* DefaultSceneRoot
  * Scene
    * Camera
      * Score
        * ScoreLabel
      * Health
        * HealthLabel
## Event Graph
### Variables
* isDead (bool): if the player is dead.
* VRPawnPaused (bool): if the pawn is paused. This is how we specify if the saber or widget interaction is active.
* Saber ([Lightsaber_Blueprint](https://github.com/Jedi-Trainer/UnrealProject/wiki/Lightsaber_Blueprint) reference)
* GameMode (Reference to [VR_GameMode](https://github.com/Jedi-Trainer/UnrealProject/wiki/VR_GameMode))
* SaberColorIndex (int): Which color should be applied to the saber.
* ScoreInt (int): The score of the player.

### Events


## Functions
