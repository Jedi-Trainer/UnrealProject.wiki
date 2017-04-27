# CylinderComponent #

CylinderComponent is a C++ Component class. CylinderComponent models an untextured cylinder with collisions. It provides a method, GetRandomPoint() that will return a random point on the cylinder. This class was written for the skeletal hitbox player collision system. (See: SkeletalPlayerHitboxComponent)

## Public Methods ##

* GetRandomPoint(): Returns an FVector representing a random point on the cylinder. Useful for targeting systems to add a random offset while still aiming towards this cylinder. Originally written for droid targeting the player.
* GetStaticMeshComponent(): Returns the static mesh component used to render this cylinder and for its collisions. Useful to bind collision events to the cylinder.
* SetVisible(bool isVisible): Sets the visibility of this cylinder. Invisible cylinders are good for collisions testing, visible cylinders are primarily for testing.
* SetScale(float w, float d, float h): Sets the scale of this cylinder. Takes three floats instead of an FVector for usability.
* SetWorldTransform(FTransform newTransform): Sets the world transform of this cylinder to a given transform object. Useful to change the location / rotation / scale of the cylinder without respect to the parent actor. Originally written for the skeletal hitbox to apply the interpolated transforms between cylinders.