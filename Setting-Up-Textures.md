# Texturing The Terrain

Terrain3D supports up to 32 texture sets using albedo, height, normal, and roughness textures. All four are required and must be channel packed, which is a very common task done by gamedevs.

This page describes the [required format](#required-texture-format), and [instructions](#how-to-channel-pack-images-with-gimp) to create the files in Gimp.

Once you've created the textures externally, place them in your Godot project folder. Then create a new texture slot in the Textures panel and drag your files from the FileSystem panel into the appropriate texture slot.

## Required Texture Format

### Texture Files
You need two files per texture set, channel packed as follows:

| Name | Format |
| - | - |
| albedo_texture | RGB: Albedo texture, A: Height texture
| normal_texture| RGB: Normal map texture ([OpenGL +Y](#normal-map-format)), A: Roughness texture

### Texture Sizes
**All albedo textures and all normal textures must be the same size**. 

All texture sizes should be a power of 2 (128, 256, 512, 1024, 2048, 4096).

The albedo textures can be a different size than the normal textures. This is because all of the albedo+height textures are combined into a TextureArray and the normal+roughness textures are combined into another.

### Normal Map Format
Normal maps come in two formats: DirectX with -Y, and OpenGL with +Y. You can convert DirectX to OpenGL by inverting the green channel in a photo editing app. You can visually tell which type of normal map you have by whether the bumps are sticking out towards you (OpenGL) or pushed in away from you (DirectX). The left shapes are the clearest examples.

<img width="600" src="https://doc.babylonjs.com/_next/image?url=%2Fimg%2Fhow_to%2FMaterials%2Fnormal_maps1.jpg&w=1920&q=75"/>

### Compression Format
| Name | Format |
| - | - |
| DDS | BC3 / DXT5, linear (not srgb), Color + alpha, Generate Mipmaps. These are accepted instantly by Godot with no import settings. **Highly recommended**
| PNG | Standard RGBA. In Godot you must go to the Import tab and select: `Mode: VRAM Compressed`, `Normal Map: Disabled`, `Mipmaps Generate: On`, then reimport each file.
| Others | Other formats like KTX and TGA are probably supported as long as you match similar settings above. We use DDS.

### Other Notes

* All texture sets must have both textures or exported games will break. No null textures. The current version should prevent this from happening, by generating checkered blanks. However, it's best to remove unused texture slots to save memory. You can only remove them from the end of the list, and you can reorder textures by changing their ID.

* Textures can be channel packed in in tools like Photoshop, Krita, [Gimp](https://www.gimp.org/), or many similar tools. Working with alpha channels in Photoshop and Krita can be a bit challenging, so we recommend Gimp. See [How to Channel Pack Images with Gimp](#how-to-channel-pack-images-with-gimp) below.

* You can create DDS files by exporting them directly from Gimp, exporting from Photoshop with [Intel's DDS plugin](https://www.intel.com/content/www/us/en/developer/articles/tool/intel-texture-works-plugin.html), or converting RGBA PNGs using [NVidia's Texture Tools](https://developer.nvidia.com/nvidia-texture-tools-exporter).

* Some "roughness" textures are actually smoothness or gloss textures. You can convert between them by inverting it. You can tell which is which just by looking at distinctive textures. If it's glass it should be mostly black, which is near 0 roughness. If it's dry rock or dirt, it should be mostly white, which is near 1 roughness. Smoothness would be the opposite. 

## How to Channel Pack Images with Gimp

1. Open up your RGB Albedo and greyscale Height files (or Normal and Roughness).

2. On the RGB file select `Colors/Components/Decompose`. Select `RGB`. Keep `Decompose to layers` checked. On the resulting image you have three greyscale layers for RGB. 

3. Copy the greyscale Height/Roughness file and paste it as a new layer into this decomposed file. Name the new layer `alpha`.

This would be a good time to invert the green channel if you need to convert a Normalmap from DirectX to Opengl, or to invert the alpha channel if you need to convert a smoothness texture to a roughness texture.

4. Select `Colors/Components/Compose`. Select `RGBA` and ensure each named layer connects to the correct channel.

5. Your new image is channel packed properly. Now export the file with the following settings. DDS is highly recommended.

### Exporting As DDS
* Change `Compression` to `BC3 / DXT5`
* `Mipmaps` to `Generate Mipmaps`. 
* Insert into Godot and you're done.

![image](https://github.com/outobugi/Terrain3D/assets/632766/030d87a7-43ed-4fed-bac6-c69bb6fcd11a)

### Exporting As PNG
* Change `automatic pixel format` to `8bpc RGBA`. 
* In Godot you must go to the Import tab and select: `Mode: VRAM Compressed`, `Normal Map: Disabled`, `Mipmaps Generate: On`, then click `Reimport`.

![image](https://github.com/outobugi/Terrain3D/assets/632766/d30fa7c4-177c-491f-bcaa-962f9a1f0c6b)
