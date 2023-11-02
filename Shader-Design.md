This document describes how the terrain shader works in 0.8.4. It is under development in [#234](https://github.com/TokisanGames/Terrain3D/pull/234). The current shader is conceptually the same, but some minor points are different.

Before reading about the shader, please understand the whole terrain [system design](System-Design).

### Uniforms

[Terrain3DMaterial](Terrain3DMaterial) exposes uniforms found in the shader, whether we put them there or you do with your own custom shader. Uniforms that begin with `_` are considered private and are not exposed. However you can access them via code. You can create your own private uniforms.

These notable [Terrain3DStorage](Terrain3DStorage) variables are passed in as uniforms:
* `_region_map`, `_region_offsets` to define the location and IDs of regions (sculpted areas)
* `_height_maps`, `_control_maps`, and `_color_maps` texture arrays define the elevation, textures, and colors of the terrain
* `_texture_array_albedo`, `_normal` are the texture arrays generated from all individual textures

### Vertex() & Supporting functions

Next are `get_region_uv/_uv2()` which take in UV coordinates and return region coordinates, either absolute or normalized. It also returns the region ID, which is used in the map texture arrays above.

Optionally, world noise is inserted here, which generates fractal brownian noise to be used for background hills outside of your regions. It's a visual gimmick only and does not generate collision.

`get_height()` returns the value of the heightmap at the given location. If world noise is enabled, it is blended into the height here.

Finally `vertex()` sets the UV and UV2 coordinates, and the height of the mesh vertex. Collision is set by the CPU, but the flat terrain mesh is moved to the corresponding location here with `VERTEX.y = get_height(UV2)`.

### Fragment() 

**Normal calculation**

Starting with `fragment()` this time, the first step is to calculate the terrain normals. They are not calculated in `vertex()`. On other terrain systems there might be optimizations to be had by doing so, however this does not work on a clipmap terrain because the vertices spread out on lower LODs. Certain things like normals look strange when the vertices used for calculation suddenly separate on further LODs. So we calculate normals per pixel.

**Grid creation**

Next we create a grid 1 unit wide using the `mirror` and `index00UV`-`index11UV` variables. This defines 4 fixed points around the current pixel.

Then the control maps are queried for each of the 4 grid points and stored in `control00`-`control11`.

The textures at each point are looked up and stored in an array of structs. If there is an overlay texture, the two are height blended here. Then the 4 vertices are bilinearly interpolated to get the final pixel values.

Interestingly there is potential for optimization here since we are not looking up control and texture values per pixel but per vertex, these lookups could be moved to vertex() instead of fragment(). This has been experimented with but sadly it breaks down in lower LODs since the the vertices are further spread apart. It would be interesting to experiment with a very large LOD0 and see if the savings on lookups per pixel outweighs the more complex mesh. This is plausible since rendering the mesh is very fast, while the pixel shader is much slower.

**Texture Sampling - Splat map vs Index map?**

It's trivial to store one texture value for any given location on a control map. However, what if we want to blend two or more textures at that point? How do we identify up to 16 or 32 textures? How do we blend them?

[Zylann's HTerrain](https://github.com/Zylann/godot_heightmap_plugin/) supports 16 textures, which are detailed by 4 splatmaps. Each 32-bit splatmap has 4 channels of RGBA. This means each pixel in the heightmap is represented by 4 bytes per 4 splatmaps, for a total of 16 1-byte slots. Each slot can contain a strength value of 0-255. All 4 splatmaps are sampled, and of the 16 values, the 4 strongest are then height blended together, per pixel. In practice the blending is not perfect and 3 textures in an area can generally blend well blend together well. Some combinations of 3 or adding in a 4th starts to present artifacts.

Our approach, [made by cdxntchou](https://github.com/cdxntchou/IndexMapTerrain), is to sample a control map at 4 fixed grid points surrounding the pixel. On LOD0 these align to vertices, but on lower LODs, they do not. The 4 surrounding samples have a base texture, possibly an overlay texture, and a blending value. In practice getting 3 or 4 textures in an area is feasible as long as only 2 textures are blending per pixel.

Comparing the two methods:

* Texture quantity - We are limited to 2 textures per pixel, though in practice it's feasible to get 3-4 textures in an area. HTerrain can technically blend 4 textures per pixel, though in practice it generally can get 3-4 in an area. Though though blending that many may introduce artifacts.
* Blending - HTerrain has a full range variable for blending values, and provides a smooth painting experience. We limit blending values to fixed amounts, so the transition between values is stepped. At this time our painting is clunky and blocky. However, I don't believe this is a problem with the shader, but rather our painting code.
* Lookups - HTerrain has 16 lookups per pixel. Our method has 8-16 depending on if this pixel blends in an overlay texture or not.
* Memory - HTerrain stores 16 textures in 4 bytes per pixel. We could store that in 12 bits. We provide 32 textures however. 32 textures using the same splatmap method would require 8 bytes per pixel. We do it in 15 bits. So on a 4096 x 4096 terrain with 16M pixels, HTerrain identifies 16 textures in 64MB (32 would be 128MB). We can specify 32 textures in 30MB.


**Calculating weights**

Since this pixel exists within four points on a grid, we can use bilinear interpolation to calculate weights based on how close we are to the grid points. e.g. The current pixel is 75% to the next X and 33% to the next Y. We combine these values with the blended texture height value to calculate our final weights.

**Applying PBR**

Lastly, we calculate our final PBR values by using a weighted average of the four surrounding grid points.

The color map is looked up. Then all PBR values are sent to the GPU.

