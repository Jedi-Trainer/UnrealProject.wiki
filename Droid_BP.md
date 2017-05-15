# Droid_BP #

Droid_BP is a Blueprint Actor class for the training droid that fires bolts at the player. It consists of a point (now an invisible model) which revolves around the scene route (which should be centered near the player) and a firing vector attached to the model which rotates to follow the player.

It is worth noting that the droid blueprint was one of our first Unreal blueprints. As a result, it contains some unnecessary artifacts and bad practices that we have not yet refactored. Most notably it uses events in place of functions in many cases and has several unnecessary meshes used as attachment points for other components.

## Components ##

* DefaultSceneRoot
  * DroidSphere - A sphere representing the position of the droid. Since the droid is now rendered using a 3D model, this component is invisible. It is used for collisions and to keep track of the revolution of the droid around the scene route. Consider renaming this component to something more appropriate. 
    * Projectile Spawn Point - This is an 'arrow component' which stores the forward direction of the droid muzzle. It should always be pointed towards a target point on the player's hitbox. It is used to get the location and rotation to use when spawning projectiles.
    * DroidMesh - The droid's 3D model. It is parented to 'DroidSphere' so that it visible moves to face the target point.
  * RotatingMovement - A rotating movement component that handles the rotation of the droid about the scene root.

## Construction Script ##

The Construction Script for Droid_BP binds the variables Rotation Rate, Pivot Translation, and Rotation in Local Space to the RotatingMovement component.

## Event Graph ##

### Variables ###

* Rotation Rate - Property bound to RotatingMovement.
* Pivot Translation - Property bound to RotatingMovement.
* Rotation in Local Space - Property bound to RotatingMovment.
* Mesh - Unknown. Possible unnecessary declaration?
* Random Time - Unknown. Possible unnecessary declaration?
* VR_PawnReference - Reference to the VRPawn to prevent redundant look ups
* TargetingOffsetVector - A random vector to add to the TargetVector to vary it so it is not facing directly at the target.
* TargetVector - Vector to the target.
* DroidPaused - Boolean representing whether or not the droid is in a paused state.
* NextRotation - Rotator to update Rotation Rate to. (TODO Explain further)
* Rotation Direction - Integer to store the sign (positive or negative) of the rotational speed.
* Max Speed - The maximum rotational speed the droid can move at. It can be accessed publicly so that the game mode can modify the droid's speed as the player's score increases.
* Min Fire Rate - The minimum time between shots. Like Max Speed, it can be changed outside the droid for the purpose of modifying difficulty.
* Max Fire Rate - The maximum time between shots. Like Max Speed, it can be changed outside the droid for the purpose of modifying difficulty.
* Projectile Speed - The initial velocity of spawned projectiles. Like Max Speed, it can be changed outside the droid for the purpose of modifying difficulty.

### Events ###

* EventTick - Overrides base world tick. Called every frame. Linear interpolate the rotation of the 'DroidMesh' component towards the target vector, which should point towards a part of the player's body. Then update the target vector.

* InitDroid - An event fired to initialize the droid after the game starts. It enables input for debug controls, gets a reference to the player pawn, and begins the firing and rotation timers.
* Fire - An event which spawns a [projectile](https://github.com/Jedi-Trainer/UnrealProject/wiki/DroidProjectile) at the projectile spawn point and plays a sound.
* StartFiringTimer - An event which begins the firing timer that calls "Fire()" at a random interval between 0.5 and 2 seconds.
* StartRotationTimer - An event which begins the rotation timer. The rotation timer loops at a random interval between 0.5 and 2 seconds. It calls the event ChangeRotationalSpeed, which selects a random direction and speed and applies it to the rotation rate, with angle constraints.
* PauseDroid - Stops the movement and firing of the droid. It is no longer used for the pause menu because Unreal engine is paused, however it is still necessary for the endgame.
* UnpauseDroid - Resumes movement and firing.