The KorGE Asset Manager helps you to organize your game assets, to load and unload
them on demand.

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




Classes:
- AssetStore
- AssetModel
- AssetReload

Dependencies:
- Korge-parallax
- Korge-ldtk