# SkeletalPlayerHitboxComponent #

SkeletalPlayerHitboxComponent is a C++ Component class. It extends [PlayerHitboxComponent](https://github.com/Jedi-Trainer/UnrealProject/wiki/PlayerHitboxComponent). The Skeletal Player Hitbox system uses four cylinders to represent the player's body. These cylinders are interpolated such that the head cylinder moves with the VR headset and the pelvis cylinder follows the position of the headset but does not rotate with respect to the headset. The chest and abdomen are interpolated between each other and the head and pelvis.

## Public Methods ##

* GetRandomPoint(): Overridden from base class. This version of GetRandomPoint must randomly select a cylinder and return a point on that cylinder.

## Protected Methods ##

* initHitboxCollider(): Overridden from base class. This implementation of initHitboxCollider() must initialize each of the cylinders in the skeleton.

## Constants ##
* HeadScaleX
* HeadScaleY
* HeadScaleZ
* ChestScaleX
* ChestScaleY
* ChestScaleZ
* AbdomenScaleX
* AbdomenScaleY
* AbdomenScaleZ
* PelvisScaleX
* PelvisScaleY
* PelvisScaleZ
* ChestOffset
* AbdomenOffset
* PelvisOffset