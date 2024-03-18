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



Classes:
- AssetStore
- AssetModel
- AssetReload

Dependencies:
- Korge-parallax
- Korge-ldtk