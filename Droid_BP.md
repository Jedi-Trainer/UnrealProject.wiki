# Droid_BP #

Droid_BP is a Blueprint Actor class for the training droid that fires bolts at the player. It consists of a point (now an invisible model) which revolves around the scene route (which should be centered near the player) and a firing vector attached to the model which rotates to follow the player.

## Components ##

* DefaultSceneRoot
  * DroidMesh - A sphere representing the position of the droid. Since the droid is now rendered using a 3D model, this component is invisible. It is used for collisions and to keep track of the revolution of the droid around the scene route. Consider renaming this component to something more appropriate. 
  * Muzzle - This component is another invisible mesh. It used to show the muzzle of the droid where the blast fired from. Now it is used as a parent for the actual mesh and the spawn point.
    * Projectile Spawn Point - This is an 'arrow component' which stores the forward direction of the droid muzzle. It should always be pointed towards a target point on the player's hitbox. It is used to get the location and rotation to use when spawning projectiles.
    * StaticMesh - The droid's 3D model. It is parented to 'muzzle' so that it visible moves to face the target point.
  * RotatingMovement - A rotating movement component that handles the rotation of the droid about the scene root.