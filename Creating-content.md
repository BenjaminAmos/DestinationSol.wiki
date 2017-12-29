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
Once you created your module, you can enable it in-game by going to the ModuleManager class, and adding your module to the list `requiredModules`.

## Type of content that can be added
This section covers the type of content that can be added to the game, and what files are required for each type of content.

### Ships
Every ship lives under the `/moduleName/assets/ships` directory, in it's own subfolder. To define a ship, you need to provide 3 files - a configuration file (`shipName.json`), a ship icon (`shipNameIcon.png`) and a texture (`shipName.png`). As things stand, the texture is a power-of-two (128x128, 256x256 or 512x512, depending on the size of ship) colored sprite with transparency, whereas the ship icon is a scaled down (32x32) black-and-white version of the texture.
The configuration is a json file, consisting of the following attributes:
- size: A float representing the scale of the ship sprite in-game.
- maxLife: An integer representing the maximum hp of the ship.
- type: A string representing the class of the ship. All ships will have the "std" type, whereas the Capital ships will have the "big" type.
- price: An integer representing how expensive the costs ship in-game.
- ability: TODO
- e1Pos: TODO
- e2Pos: TODO
- displayName: A string representing the user-friendly name of the ship.
- engine: A fully qualified (for instance, `core:implerialEngine`) engine name.
- gunSlots: TODO
- rigidBody: The collision hull of the ship. Can be exported via Box2D-Editor.

### Items
Every item lives under the `/moduleName/assets/items` directory, in it's own subfolder. Depending on the type of item, you need to provide a configuration file (`itemName.json`), an item icon (`itemNameIcon.png`), a texture (`itemName.png`), or some combination of these. As things stand, the texture is a power-of-two (for instance, 64x16) colored sprite with transparency, whereas the item icon is a scaled down (32x32) black-and-white version of the texture.
The configuration is a json file, consisting of the following attributes:
- TODO

### Configs
TODO