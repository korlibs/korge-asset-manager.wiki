The KorGE Asset Manager helps you to organize your game assets, to load and unload
them on demand.

## Game Asset Types

Game assets can be separated into 4 groups:

- `Common`
- `World`
- `Level`
- `Special`

`Common` assets specify all game data which will be loaded once at startup. They will
be used during the whole life cycle of the game and should never be unloaded.
Examples for such assets are menu fonts, textures for game objects which are used in
all levels, etc.

`World` assets specify game data which will be loaded when the player enters a
specific world. A world consists of multiple levels. That means, when the player
progresses from one level of a world to another level than the `World` assets can
stay in memory and does not need to be loaded again. If the player leaves a
specific world than the associated `World` asset can be unloaded. Unload of
old `World` assets is automatically done when loading a new set of `World` assets.

The same like for `World` applies also for the asset types `Level` and `Special`.
That means assets which are used only in one level can be loaded at the beginning
of the level as `Level` assets. When the player enters the next level than by
loading new `Level` Assets the old `Level` Assets are automatically unloaded.

`Special` assets can be used within a level to load e.g. sounds and textures
for a specific boss-fight. Once that enemy was defeated the sounds and textures
are not needed anymore in the level since the boss emeny will not occure a second
time. Thus, a new set of `Special` assets can be loaded for the next secion 
or boss-fight within the same level. This helps to keep loading times down
at the beginning of the level since not all assets are loaded at once.

## Game Asset Config

The class `AssetModel` describes the configuration of loadable game assets.

- Image
- Parallax Background
- Level Maps(Tiled and LDtk)
- Sound
- Font


Classes:
- AssetStore
- AssetModel
- AssetReload

Dependencies:
- Korge-parallax
- Korge-ldtk