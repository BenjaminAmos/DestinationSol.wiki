## Introduction
Since v2.0.0, Destination Sol has started using [Gestalt](https://github.com/MovingBlocks/gestalt) to manage modules, as well as loading of assets. Currently, this includes two components of Gestalt:
- Gestalt Asset, which is responsible for load assets
- Gestalt Module, which is used to partition the content into "Modules". This allows content creators to easily add content to the game, without messing around with the engine itself.
This tutorial aims to cover the basics of how Modules in Gestalt work, and how you can quickly get started with creating new content for Destination Sol. Note that this tutorial is not aimed to be a comprehensive guide about Modules in general, since the Gestalt wiki covers that pretty well.

## Modules
Modules in Destination Sol are situated under the `/modules/` folder. To add your own module, simply create a new folder containing a `Module.info` file in that directory. The `module.info` file contains basic information about the Module, like the `id` (a unique string that will be used to namespace all the assets of that module), `version` (like "2.0.0"), `displayName` (a user-friendly version of the id) and the `description` (a user-friendly short description of the contents of the module).

For the purpose of this tutorial, we'll use the `federal` module as reference.
This is what the `module.info` file for `federal` looks like:
```
{
    "id" : "federal",
    "version" : "0.0.1",
    "displayName" : "Federal Faction",
    "description" : "Ships and other content to enable the federal faction in-game."
}

```

Right now, modules in Destination Sol only support asset files, and not code files. All these assets are placed under the `assets` subfolder, that is situated in the root directory of your module along with the info file. The `assets` folder contains other sub-folders, that contain specific types of assets.
Here is what the folder structure for `federal` looks like:
```
--- Federal
  |
  --- module.info
  --- assets
    |
    --- configs
    --- items
    --- ships
```
Once you created your module, you can enable it in-game by going to the ModuleManager class, and adding it to the list `requiredModules`.

## Type of content that can be added
This section covers the type of content that can be added to the game, and what files are required for each type of content.

### Ships
Ships have their own creation guide, [here](https://github.com/MovingBlocks/DestinationSol/wiki/Creating-a-Ship).

### Items
Every item type lives under the `/moduleName/assets/items` directory, in it's own subfolder. Depending on the type of item type, you need to provide a configuration file (`itemName.json`), an item icon (`itemNameIcon.png`), a texture (`itemName.png`), or some combination of these. As things stand, the texture is a power-of-two (for instance, 64x16) colored sprite with transparency, whereas the item icon is a scaled down (32x32) black-and-white version of the texture. 

**Note:** The naming convention for the items and their respective icons is important. For example, if your gun is called the "Gun Gun", you might name your it's subdirectory `gunGun`. This means the config must be `gunGun.json`, the icon texture must be `gunGun.png`, and the icon must be `gunGunIcon.png`.

A typical items folder hierarchy might look like this (taken from the [formic](https://github.com/DestinationSol/formic) module):

```
items
├── clips
│   └── uraniumClip
│       ├── uraniumClipIcon.png
│       └── uraniumClip.json
└── guns
    ├── gryazevShipunov
    │   ├── gryazevShipunovIcon.png
    │   ├── gryazevShipunov.json
    │   └── gryazevShipunov.png
    └── superShotgun
        ├── superShotgunIcon.png
        ├── superShotgun.json
        └── superShotgun.png

```

***

Configuration files for items vary from item type to item type. We'll go over some of the basic ones here.

#### Gun Configs
As configuration files go, gun files are pretty straight forward. The following gun config belongs to the Gryazev Shipunov from the [formic](https://github.com/DestinationSol/formic) faction.

```
{
    "fixed": true,
    "maxAngleVar": 2,
    "angleVarDamp": 10,
    "angleVarPerShot": 1,
    "timeBetweenShots": 0.02,
    "reloadTime": 1,
    "price": 500,
    "clipName": "formic:uraniumClip",
    "gunLength": 0.25,
    "displayName": "Gryazev Shipunov",
    "lightOnShot": true,
    "shootSounds": [
        "core:fixedGunShoot0",
        "core:fixedGunShoot1"
    ],
    "reloadSounds": [
        "core:fixedGunReload"
    ]
}
```

Here is the function of each attribute:

* fixed: A boolean the controls whether the gun can rotate or not. "true" indicates the gun cannot rotate
* maxAngleVar: A float that controls the maximum angle variation for a shot from the center of the gun. The higher the number, the wilder the gun shoots.
* angleVarDamp: A float that puts a "damper" on the angle variation. The higher the number, the longer it takes for the shots to spread out
* angleVarPerShot: A float that controls how much the angle of the bullet can vary from shot to shot. A high number indicates more spread
* timeBetweenShots: A float controlling how fast your gun fires, lower = faster.
* reloadTime: The amount of time in seconds that it takes for the gun to reload
* price: The amount the gun costs to buy at a station
* clipName: The module path of the clip the gun uses to fire. Notice the `formic:` prefix. You must denote the module.
* gunLength: A multiplier used to control the gun length. <1 means you're scaling the gun down, >1 means you're scaling it up
* displayName: The name to be displayed in inventories and trading stations
* lightOnShot: Whether the gun should show a light at the muzzle when it fires
* shootSounds: An array to iterate over when firing the gun. Each string is a module path to an audio asset to be played
* reloadSounds: Same as `shootSounds` but for when the gun reloads

#### Clip and Projectile config & creation

Clips and Projectiles have their own dedicated page, [here](https://github.com/MovingBlocks/DestinationSol/wiki/Projectiles-&-Clips).

### Configs
TODO