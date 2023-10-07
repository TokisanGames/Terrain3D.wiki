In general, you want to exactly match the plugin version to the engine version. It may work with minor variations (eg 4.1, 4.1.1, or higher), but that entirely depends on Godot's development at any given moment. You'll know it won't work if it crashes or fails to load on startup.

We release binaries for the current engine we're using. If you need to match a specific version, you'll need to undo the commit changes shown in the table below, and then change the version of your godot-cpp directory and build the plugin yourself as explained in [Building From Source](https://github.com/TokisanGames/Terrain3D/wiki/Building-From-Source).

The last tagged release is the version of Terrain3D used when that version of the engine was in use, primarily for reference or testing. There likely have been many changes since then. 

If you wish to use the current version of Terrain3D with say 4.0, you'll want to checkout the `main` branch, then undo the commits listed for 4.2, 4.1, etc. Some of those changes might be benign and easily removed, such as the first from 4.0 to 4.1. Others will utilize new features of Godot that have been introduced in later versions. In those cases, you'll need to wait until Godot backports those features to your version (primary use case), or modify Terrain3D to get it working (likely very difficult).

|Version|Commit to undo|Last tagged release|
|-----|----|----|
|4.0 -> 4.1|[da4551](https://github.com/TokisanGames/Terrain3D/commit/da455147d18674d02ba4b88bd575b58de472c617)|[4.0.3](https://github.com/TokisanGames/Terrain3D/releases/tag/v0.8-alpha_gd4.0.3)|
