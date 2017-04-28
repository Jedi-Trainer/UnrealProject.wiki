# PlayerHitboxComponent #

PlayerHitboxComponent is a C++ Actor class. It represents a bounding box for a player in VR that can be struck by projectiles. This class is meant to be implemented by several styles of hitbox depending on what is needed to accurately track the player. It also stores the player health.

## Public Properties ##

* bool isVisibleDebug: If true, the player hitbox will be rendered. Useful for testing.

* UMaterial* hitDisplayMaterial: The material to be applied to the hit display marker which appears when the player is struck. It is recommended that this material be set through blueprints.

## Public Methods ##

* GetHealth(): Returns the remaining health of the player as an integer.

## Protected Methods ##

* initHitboxCollider(): Function to initialize the components used to detect collisions. Should be overridden by child classes.

* onHit(): Event handler to be called upon collision with another object.

## Constants ##

These constants should be replaced with configuration settings.

* STARTING_HEALTH
* SCALE_FACTOR
* VERTICAL_OFFSET