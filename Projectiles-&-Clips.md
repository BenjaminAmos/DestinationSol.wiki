## Projectile

A projectile is a bullet that a gun fires. To add new projectiles to a module you need to add a projectile configuration file to your module's configs.

**A projectile consists of 2 parts**:
* A texture of the projectile in _assets/textures/projectiles/_
* A clip that is actually attached to the gun to fire the projectile.

The **properties** of projectile must be defined in _/configs/projectilesConfig.json_ . These include:
* Damage - _dmg_
* Damage Type - _dmgType_
* Speed of the projectile - _spdLen_
* Texture - _tex_
* Size of the texture (scale) - _texSz_
* The collision effect settings (the glowing animation for gun fire) _collisionEffect_
    * The effect file - _explFire_
    * Size - _size_
    * Texture for the collision effect - _tex_
    * Tint for the effect - _tint_
* The sound for the firing effect - _collisionSound_

An **example** of the config from the caution module:

```json
{
    "rbc": {
        "dmg": 3,
        "dmgType": "energy",
        "spdLen": 6,
        "tex": "rbc",
        "texSz": 0.15,
        "collisionEffect": {
            "effectFile": "core:explFire",
            "size": 0.1,
            "tex": "core:fire",
            "tint": "220 0 0"
        },
        "collisionSound": "core:blastCollision"
    }
}
```

## Clips
TODO