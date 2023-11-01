## Internal Data Storage

A `Terrain3DStorage` object stores all terrain data in the following containers:

### Height Maps
* `TypedArray<Image> height_maps;`
* Godot type `Array[Image]`
* Image Format: `FORMAT_RF`, 32-bit per pixel as full-precision floating-point

Defines the height value of the terrain at a given pixel. This is sent to the vertex shader on the GPU which modifies the mesh in real-time.

Editing is always done in 32-bit. We do provide an option to save as 16-bit, which converts to 32-bit on load and back to 16-bit on save.

### Control Maps
* `TypedArray<Image> control_maps;`
* Godot type: `Array[Image]`
* Image Format: `FORMAT_RGB8`, 24-bits per pixel as three 8-bit components

Defines which texture index is used at a given pixel. 

In alpha this is specified as:
* r = base texture index
* g = overlay texture index
* b = blend value between the two

We have limited the total number of textures to 32 so we can reserve bits on this map. 

In beta, this map it will look something like this:
* 5 bits - base texture
* 5 bits - overaly texture
* 3 bits - blend index 
* 3 bits - uv scale index
* 3 bits - slope index
* 3 bits - rotation index
* 1 bit - hole
* and more reserved for other paintable features or more textures

The 3 bit indices above are used to select a value from an 8-index array of values between 0-1, such as `{ 0.0f, .125f, .25f, .334f, .5f, .667f, .8f, 1.0f };` This allows us to store full range 0-1 values that would normally require 8 bits (256 values) in only 3 bits (8 values), since the fine gradations are not important. This idea came from the Witcher 3 presentation.

### Color / Roughness Maps
* `TypedArray<Image> color_maps;`
* Godot type: `Array[Image]`
* Image Format: `FORMAT_RGBA8`, 32-bits per pixel as four 8-bit components

RGB is used for color, which is `multiplied` by albedo in the shader. Multiply is a blend mode that only darkens.

A is used for a roughness modifier. A value of 0.5 means no change to the existing texture roughness. Higher than this value increases roughness, lower decreases it.

### Region Map
* `PackedByteArray _region_map`

An 16x16 array that corresponds to the physical 16x16 layout of regions. The values correspond to the ID number of the region. The ID is used in other arrays. A value of 0 means no region at this location, so the ID is stored here with +1 and removed when read.

This is the opposite of `region_offsets`. See below.

This property is not saved as it is generated on the fly. It's also not exposed, but could be.

### Region Offsets

* C++ `TypedArray<Vector2i> _region_offsets;`
* Godot type: `Array[Vector2i] region_offsets`

A Vector2i array of active regions in region grid coordinates (+/-8, +/-8). e.g. `{ (0, 0), (-1, 3), (1, 1) }`. It is ordered by the sequence in which regions were created, not by location. 

This property is saved.

This is the opposite of `region_map`. Here is how these two arrays are used:

* **region_map** - access x,y location to get region id index: `region_id = region_map[y*region_map_size + x] - 1`

* **region_offsets** - access region id index to get x,y location: `position = region_offsets[region_id]`


-----

## Format Changelog
The format version is found as `Terrain3DStorage.version` and visible in the inspector under `Storage/Version`. 
(`data_version` and `Read Only/Version` before v0.8.4).
* Pending: 0.842 - Control map changed from FORMAT_RGB to 32-bit packed integer (encoded in FORMAT_RF)
* 0.841 - Colormap painted/stored as srgb and converted to linear in the shader (prev painted/stored as linear). [64dc3e4](https://github.com/TokisanGames/Terrain3D/commit/64dc3e4b5e71c11ac3f2cd4fedf9aeb7d235f45c)
* 0.84 - Separated material processing from Storage as a `Terrain3DMaterial` resource. [#224](https://github.com/TokisanGames/Terrain3D/pull/224/)
* 0.83 - Separated Surfaces (textures) from Storage as a `Terrain3DTextureList` resource. [#188](https://github.com/TokisanGames/Terrain3D/pull/188/)
* 0.8 - Initial version