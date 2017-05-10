# VR_Pawn

## Components

* SteamVRChaperone
* DefaultSceneRoot
  * Scene
    * Camera
      * Score: A HUD text element displaying the current score.
        * ScoreLabel: A label above the score that displays "Score".
      * Health: A HUD text element displaying the current health.
        * HealthLabel: A label above the health that displays "Health".
      * SkeletalPlayerHitbox: An instance of [SkeletalPlayerHitboxComponent](https://github.com/Jedi-Trainer/UnrealProject/wiki/SkeletalPlayerHitboxComponent).
    * Capsule
    * ControllerL
    * ControllerR
      * Lightsaber_Blueprint: An instance of [Lightsaber_Blueprint](https://github.com/Jedi-Trainer/UnrealProject/wiki/Lightsaber_Blueprint).
      * WidgetInteraction: The pointer the player uses on the pause and end game menus to select buttons. It is visible as a red line when "ShowDebug" is enabled.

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
