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
* Event BeginPlay: At the beginning of play, cast the Lightsaber Blueprint child component to a [Lightsaber_Blueprint](https://github.com/Jedi-Trainer/UnrealProject/wiki/Lightsaber_Blueprint) and store in Saber. Then bind Saber's HitProjectileDispatcher to the event SetScore.
  * SetScore: Delegate bound to HitProjectileDispatcher in Saber. Increments the score and calls the event dispatcher OnScoreChanged.
* Event Tick: Update the score text and health text, then check for a death condition and end the game if needed.
* MotionController (R) Thumbstick: Allows the player to interact with the menu by pressing the controller thumbpad.
* TriggerPulled: If the VR_Pawn is paused, it will allow the player to interact with a menu via pulling the trigger. If the VR_Pawn is not paused, it will call Trigger Pulled on the [Lightsaber_Blueprint](https://github.com/Jedi-Trainer/UnrealProject/wiki/Lightsaber_Blueprint), which toggles the lightsaber on and off.
* PauseVRPawn: Called when the game is paused. Calls Pause Saber to turn of the lightsaber and turns off the HUD.
* UnpauseVRPawn: Called when the game is unpaused. Calls Unpause Saber to turn on the lightsaber and turns on the HUD.
* GripButtonPressed: Currently disconnected and not in use. When connected, controls the lightsaber color. We found that it was too easy to bump while playing, so we disconnected it.

