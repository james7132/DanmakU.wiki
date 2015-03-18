In DanmakuUnity2D, bullets are defined using **ProjectilePrefabs**. While ProjectilePrefabs are attached as behaviors to a GameObject, they are assets, and thus not intended to be used directly or through standard Unity prefab instantiation. Rather they're simply container objects that contain data about a bullet, created as a Prefab/GameObject for easy in-editor editing.

A ProjectilePrefab has 4 components:
* The ProjectilePrefab script itself.
 * This is purely for scripts to reference, no actual straight data is stored in the script itself.
* A 2D Collider. (For now, only Circle Colliders are supported)
 * This defines the collision behavior of the bullet. AKA the bullet's hitbox.
* A Sprite Renderer.
 * This defines the look and feel of the bullet.
* (Optional) A set of ProjectileControlBehaviors.
