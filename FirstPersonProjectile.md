# FirstPersonProjectile #

FirstPersonProjectile is a Blueprints actor class. It is used to represent the projectiles the droid fires at the player. It handles collision events by checking if the object it collides with is part of the lightsaber actor. If not, it destroys itself and leaves a particle system and sound. Otherwise the projectile reflects. TODO Consider refactoring the name.

## Components ##

* FirstPersonProjectile(self) - the root of the actor
  * CollisionComponent - A sphere used to detect collisions.
    * Sphere - The mesh component that is visible to the player.
  * Projectile - The projectile physics component that gives the projectile its velocity and bounces on impact.

## Event Graph ##

### Variables ###

* isDeflected - Boolean that is toggled to true after the projectile has been deflected by any part of the blade. That way consecutive hits will not be counted towards the score.

### Events ###

* Event Hit - Event fired upon collision. First, the projectile attempts to cast the other object to a Lighstaber_Blueprint actor. If the cast fails, the projectile self destructs, spawns a particle system, and plays a sound.