*Updated for 0.8.4*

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
* Godot type `Array[Image]`
* Exact Image Format: `FORMAT_RF`, 32-bit per pixel as full-precision floating-point
* Interpreted Image Format: 32-bit unsigned integer per pixel

Godot doesn't fully support integer Image formats. So, we store the data as a 32-bit float Image and Texture. However, we read or write pixels as a 32-bit unsigned integer. We do not convert int/float values so there is no precision loss. The values are meaningless interpreted as floats. We read or write 32-bit uints directly from/into the memory block, both in C++ and the shader.

Next, we process the uint as a bit field with the following definition, starting with the left most bits:

| Description | Range | # Bits | Bit #s | Encode (C++) | Decode (GLSL)
|-|-|-|-|-|-|
| Base texture id | 0-31 | 5 | 32-28 | `(x & 0x1F) <<27` | `x >>27u & 0x1Fu`
| Overlay texture id | 0-31 | 5 | 27-23 | `(x & 0x1F) <<22` | `x >>22u & 0x1Fu`
| Texture blend | 0-255 | 8 | 22-15 | `(x & 0xFF) <<14` | `x >>14u & 0xFFu`
| ... reserved ... | | | 
| Hole: 0 draw terrain, 1 discarded | 0-1 | 1 | 3 | `(x & 0x1) <<2` | `x >>2u & 0x1u`
| Navigation: 0 no, 1 yes | 0-1 | 1 | 2 | `(x & 0x1) <<1` | `x >>1u & 0x1u`
| Autoshader: 0 auto, 1 manual | 0-1 | 1 | 1 | `x & 0x1` | `x & 0x1u`

* Possible future plans for reserved bits:
  * 5 bits - 32 paintable particles
  * 3 bits - paintable uv scale array index+
  * 3 bits - paintable slope array index+
  * 3 bits - paintable rotation array index+
  * 1 bit - paintable navigation mesh
  * 2 bits - 4 layers (including Hole above, eg water, non-destructive, hole, normal mesh) 
  * 1 bit - future use (maybe added to particles)
  * | Texture blend weight array index+ | 0-7 | 3 | 22-20 | `(x & 0x7) <<19` | `x >>19u & 0x7u`
  * Array for all + marked 3-bit indices above: `{ 0.0f, .125f, .25f, .334f, .5f, .667f, .8f, 1.0f }`;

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
* 0.842 - Control map changed from FORMAT_RGB to 32-bit packed integer (encoded in FORMAT_RF) [#234](https://github.com/TokisanGames/Terrain3D/pull/234/)
* 0.841 - Colormap painted/stored as srgb and converted to linear in the shader (prev painted/stored as linear). [64dc3e4](https://github.com/TokisanGames/Terrain3D/commit/64dc3e4b5e71c11ac3f2cd4fedf9aeb7d235f45c)
* 0.84 - Separated material processing from Storage as a `Terrain3DMaterial` resource. [#224](https://github.com/TokisanGames/Terrain3D/pull/224/)
* 0.83 - Separated Surfaces (textures) from Storage as a `Terrain3DTextureList` resource. [#188](https://github.com/TokisanGames/Terrain3D/pull/188/)
* 0.8 - Initial version