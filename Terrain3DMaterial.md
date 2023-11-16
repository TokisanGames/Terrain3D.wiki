Updated for 0.8.4

# Class:   Terrain3DMaterial
_Inherits:   Resource <   RefCounted <   Object_

This class handles options for both the built-in shader and any custom shader. It collects compiled texture data from the other classes and sends all of it to the shader via the RenderingServer.

It is a savable resource, so you can save it to disk and use the same material settings in multiple scenes that use Terrain3D. The amount of data is small, assuming you have saved your textures to disk, so it can be saved as a git-friendly, text based `.tres` file or left within the scene file.

While it does mimic some of the functionality of ShaderMaterial, it does not derive from any of the Godot Material classes. It will not pass any `is Material` checks, as it is a `Resource`.

## Properties
#### Shader shader_override
* set_/get_*()

If shader_override_enabled is true and this Shader is valid, the material will use this custom shader code. If this is blank when you enable the override, the system will generate a shader with the current settings. So if you have a debug view enabled, the generated shader will have all of that code. A visual shader will also work here. However we only generate a text based shader so currently [a visual shader needs to be constructed](https://github.com/TokisanGames/Terrain3D/issues/226) with the base code before it can work.

#### bool shader_override_enabled
* [default: false]
* enable_shader_override(value) / is_shader_override_enabled()

Enables use of the shader override shader code above. Generates default code if shader_override is blank.

#### bool show_checkered 
* [default: false] 
* set_/get_*()

Shows a checkerboard display using a shader rendered pattern. This is turned on if the Texture List is empty. 

Note that when a blank texture slot is created, a 1k checkerboard texture is generated and stored in the texture slot. That takes VRAM. The two patterns have a slightly different scale.

#### bool show_colormap
* [default: false] 
* set_/get_*()

Places the color map in the albedo channel.

#### bool show_control_texture
* [default: false] 
* set_/get_*()

Places the control map base and overlay texture indices in the albedo channel. Red values indicate the base texture, with brightness showing texture ids 0 to 32. Green pixels indicate the overlay texture. Yellow indicates both.

#### bool show_control_blend
* [default: false] 
* set_/get_*()

Places the control map base and overlay texture indices in the albedo channel. Red values indicate the base texture, with brightness showing texture ids 0 to 32. Green pixels indicate the overlay texture. Yellow indicates both.

#### bool show_grey
* [default: false] 
* set_/get_*()

Albedo is set to 0.3 grey.

#### bool show_heightmap
* [default: false] 
* set_/get_*()

Albedo is a white to black gradient depending on height. The gradient is scaled to a height of 300, so above that or far below 0 will be all white or black.

#### bool show_roughmap
* [default: false] 
* set_/get_*()

Albedo is set to the roughness modification map as grey scale. Middle grey, 0.5 means no roughness modification. Black would be high gloss while white is very rough.

#### bool show_texture_height
* [default: false] 
* set_/get_*()

Albedo is set to the painted Height textures.

#### bool show_texture_normal
* [default: false] 
* set_/get_*()

Albedo is set to the painted Normal textures.

#### bool show_texture_rough
* [default: false] 
* set_/get_*()

Albedo is set to the painted Roughness textures. This is different from the roughness modification map above.

#### bool show_vertex_grid
* [default: false] 
* set_/get_*()

Show a grid on the vertices, overlaying any above shader.

#### bool world_noise_enabled
* [default: false] 
* set_/get_*()

Enable background hills that can be blended into the sculpted terrain. There is no collision beyond sculpted regions, so this is just for looks.

## Methods

These methods are in addition to all of the setters and getters above.

#### RID get_material_rid()

Returns the RID of the material used with the Rendering Server. This is set per instance of this class.

#### RID get_region_blend_map()

Returns the RID of the 512x512 texture used with the RenderingServer. It depicts a blurry map of region locations and is used for smoothly blending world noise into sculpted terrain.

#### Variant get_shader_param(name: StringName)

Retrieve a parameter from the active shader (built in or override).

#### RID get_shader_rid()

Returns the RID of the built in shader used with the Rendering Server. This is different from any shader override which has its own RID.

#### void set_shader_param(name: StringName, value: Variant)

Set a parameter in the active shader (built in or override).

