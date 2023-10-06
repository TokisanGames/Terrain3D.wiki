# Clipmap Terrain
Some terrain systems generate a grid of mesh chunks, centered around the camera. As the camera moves forward, old meshes far behind are destroyed and new meshes in front are created.

Like The Witcher 3, this system uses a geometry clipmap, where the mesh components are generated once, and at periodic intervals are recentered on the camera location. On each update, the vertex heights of the mesh components are adjusted by the GPU in the vertex shader, by reading from the terrain heightmap. Levels of Detail (LODs) are built into the mesh generated on startup, so don't require any additional consideration once placed. Lower detail levels are automatically placed far away once all mesh components are recentered on the camera. See Mike Savage's blog for visual examples.

### Reference Material
* NVidia GPU Gems 2: [Terrain Rendering Using GPU-Based Geometry Clipmaps](https://developer.nvidia.com/gpugems/gpugems2/part-i-geometric-complexity/chapter-2-terrain-rendering-using-gpu-based-geometry)

* Mike J Savage: [Geometry clipmaps: simple terrain rendering with level of detail](https://mikejsavage.co.uk/blog/geometry-clipmaps.html)

* GDC 2014: [The Witcher 3 Clipmap Terrain and Texturing](https://archive.org/details/GDC2014Gollent) - [Slides](https://ubm-twvideo01.s3.amazonaws.com/o1/vault/GDC2014/Presentations/Gollent_Marcin_Landscape_Creation_and.pdf)

# CPU Painting

This system currently does not paint directly on [Textures](https://docs.godotengine.org/en/stable/classes/class_texture2d.html#class-texture2d) stored VRAM on the GPU. It paints on [Images](https://docs.godotengine.org/en/stable/classes/class_image.html) stored in RAM using the CPU, which are then transferred to the GPU as textures. It's not ideal, but processing in C++ is reasonably fast. We have a hard brush size limit of 200 as larger is too sluggish.

Painting on the GPU is possible later, but there are some things needed in the engine. GPU Support is being tracked [here](https://github.com/TokisanGames/Terrain3D/issues/174).

# Architecture
Here is a diagram showing what the classes do and how they communicate. This is for the upcoming version 0.8.4 being developed in [#216](https://github.com/TokisanGames/Terrain3D/pull/216) so is a little different from 0.8.3 and before.

![image](https://github.com/TokisanGames/Terrain3D/assets/632766/68b2ab5e-b60c-443d-8ff4-00b22820b3e9)
