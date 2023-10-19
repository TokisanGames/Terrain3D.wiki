In general, you want to exactly match the plugin version to the engine version. It may work with minor variations (eg 4.1, 4.1.1, or higher), but that entirely depends on Godot's development at any given moment. You'll know it won't work if it crashes or fails to load on startup.

Often Terrain3D will build and work with future versions, but may not work backwards. When we need to make changes to work in newer versions of Godot, they are documented here. So, if you need to match a specific older version, you'll need to undo the changes in these commits, then change the version of your godot-cpp directory as explained in [Building From Source](https://github.com/TokisanGames/Terrain3D/wiki/Building-From-Source).

The last tagged release is the version of Terrain3D used when that version of the engine was in use, primarily for reference or testing. There likely have been many changes since then to both Terrain3D and that branch of Godot.

Example: Say you wish to use the current version of Terrain3D with 4.0.6. You could build the 4.0.3 tag and make sure that works with 4.0.6. Then you'd want to checkout the `main` branch, then undo the commits listed for 4.2, 4.1, etc. Some of those changes might be very easily removed, such as the first from 4.0 to 4.1. Others will utilize new features of Godot that have been introduced in later versions. In those cases, you'll need to wait until Godot backports those features to your version (primary use case), or modify Terrain3D to get it working (likely very difficult).

|Version|Commit to undo|Last tagged release|
|-----|----|----|
|4.0 -> 4.1|[da4551](https://github.com/TokisanGames/Terrain3D/commit/da455147d18674d02ba4b88bd575b58de472c617)|[4.0.3](https://github.com/TokisanGames/Terrain3D/releases/tag/v0.8-alpha_gd4.0.3)|
