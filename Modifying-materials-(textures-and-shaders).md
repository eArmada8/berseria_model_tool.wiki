# Modifying materials (textures and shaders)

This is a deep dive on materials and how to change shaders.  If you just want to change a texture, please refer to the [basic modding tutorial](https://github.com/eArmada8/berseria_model_tool/wiki/Basic-Modding-Tutorial#basic-texture-replacement).  Included in this tutorial is a tutorial on working with the secondary textures (the _D / _S textures), [here](#Understanding-the-textures).

## Understanding materials

Materials are the combination of textures and the shader (a small program used by the GPU to draw the object, contained in `TL_SHADER.TOSHDB`).  The shader will apply the textures to the object, and then modify the appearance (e.g. applying shininess and transparency).  There are not a lot of shader configurations (this is a DX9 game) but the tunable parameters can be adjusted.

Every mesh in a model must have a material applied to it.  This assignment is made in the mesh_info.json file, which is a plain text file in JSON format.  If you edit this file in notepad, you will see its assigned material.  For example, in Velvet's default outfit (`CHR_VEL_HUM_000_CHEST_MI.TOMDLB_D`), her jacket (`00_HAND0_R_VEL_HUM_000_MISHAPE.vb`) is assigned to `HAND1_VEL_HUM_000_MAT`.

Contents of mesh_info.json:
```
    {
        "id_referenceonly": 0,
        "name": "HAND0_R_VEL_HUM_000_MISHAPE",
        "mesh": 2,
        "submesh": 0,
        "node": -1,
        "flags": 83,
        "material": "HAND1_VEL_HUM_000_MAT",
        "unknown": 0,
        "data_block_size": 14936,
        "vgmap": 0
    },
```

Looking in metadata.json, we can see the material `HAND1_VEL_HUM_000_MAT`.  Note that berseria_import_model.py will look in material_info.json for the actual material definition, as information in mesh_info.json is nothing more than an assignment.

```
    {
        "name": "HAND1_VEL_HUM_000_MAT",
        "textures": [
            {
                "texture_name": "CHR_VEL_HUM_000_HAND1_C",
                "wrapS": "REPEAT",
                "wrapT": "REPEAT",
                "lod_bias": 0.0,
                "layer_options": {
                    "blend_type": 0,
                    "unk": 0,
                    "frame_count": 0
                }
            },
...
        ],
        "parameters": {
            "mat_info": {
                "material_id": 2,
                "mat_render_flags": 12288,
                "mat_alpha_flags": 0,
                "num_tex_layers": 3,
                "ani_color_slot": -1,
                "first_tex_layer": 3,
                "ani_uv_scroll_slot": -1,
                "ani_sprite_sheet_slot": -1,
                "shader_type": 8,
                "render_pass": 0,
                "unused": 0
            },
            "mat_params": {
                "fog": 1,
                "shadow_target": 0,
                "projection_target": 1,
...
```

There are 3 sections to each material:
1. The material name itself, which should be unique.
2. The texture assignments.  Three textures are assigned: (CHR_VEL_HUM_000_HAND1_C in texture slot 0), a specular / metallic reflection map (CHR_VEL_HUM_000_HAND1_S in texture slot 1), and a shadow tint / light bias map (CHR_VEL_HUM_000_HAND1_D.dds in texture slot 2).  Other shader configurations may require more (or less) textures.  For the parameters, see the next section.
3. Tuneable shader parameters.  See next section.

## Tuneable texture and shader parameters

These are the known options for the `textures` and `parameters` section of the material parameters for Tales of Berseria and Zestiria - note that some of these are AI-derived and unconfirmed, although most are from analysis of Tales of Xillia (which had a very similar structure, as revealed in the remaster files).

### Texture parameters

- `texture_name`: This is the filename of the texture, without the .totexb_d extension.
- `wrapS` and `wrapT`: These are the texture coordinate wrapping settings.  Valid options include `REPEAT`, `MIRROR` and `CLAMP`; [Here is a tutorial on what these values mean](https://webglfundamentals.org/webgl/lessons/webgl-3d-textures.html) - keep in mind the tutorial was written for WebGL, but the fundamentals are the same.
- `lod_bias`: A float that determines the quality of mipmap used when the camera is farther away from the model.
  - 0.0: default mipmap chosen
  - Positive values: lower res mipmap chosen (blurrier / less detailed)
  - Negative values: higher res mipmap chosen (sharper / more detailed)
- `layer_options`:
  - `blend_type`: 0: Over, 1: Add, 2: Subtract, 3: Multiply, 4: Multiply x 2, 5: Bump, 6: Specular (From Xillia)
  - `unk`
  - `frame_count`: The number of textures in this layer to be used in sprite sheet (flipbook) animation
- `frames`: If `frame_count` is 1 or greater, then all the texture frames will be here.

### Shader parameters

- `mat_info`:
  - `material_id`: material ID, also animation target ID
  - `mat_render_flags`: Sets multiple flags, known:
    - Bit 14 (0x4000) is double-sided.
	- Bits 12-13 are depth mode:
	  - 0 (0x0000) - no Z-test no write (always on top)
	  - 0x1000 - No Z-test, Z-write
	  - 0x2000 - Z-test, no write (transparent effect materials)
	  - 0x3000 - Both Z-test and Z-write (normal / opaque)
  - `mat_alpha_flags`: The alpha mode is set here:
    - Bits 6-7 are the main setting:
	  - 0x00 is opaque, 0x40 is alpha test and 0x80 is alpha blend (also need to add blend state bits!)
	- Bits 0-4 is the GPU blend state
	  - The table is below, but the cheat sheet is to use 0x00 is opaque, 0x41 for alpha test and 0x82 for alpha blend
	    - 0x0: NONE
	    - 0x1: ALPHA_TEST
	    - 0x2: NORMAL
	    - 0x3: ADD
	    - 0x4: SUBTRACT
	    - 0x5: ALPHA_MASK_ADD
	    - 0x6: MULTIPLY
	    - 0x7: MULTIPLY_X2
	    - 0x8: SCREEN
	    - 0x9: REVERSE_SUBTRACT
	    - 0xA: OVER_MULTIPLY
	    - 0xB: INVERSE_MULTIPLY
	    - 0xC: PRE_MULTIPLIED_NORMAL
	    - 0xD: PRE_MULTIPLIED_ADD
	    - 0xE: PRE_MULTIPLIED_SUBTRACT
	    - 0xF: ALPHA_COVERAGE
		- 0x10: ADD + Destination alpha
		- 0x11: SUBTRACT + Destination alpha
    - Bits 8-9 were used in Xillia for vertex color mode, but probably aren't used in Z/B.
  - `num_tex_layers`: The number of textures bound to this material
  - `ani_color_slot`: A pointer to a color animation slot in the animation target table.  Set to `-1` if not animated (most common).
  - `first_tex_layer`: The first texture in the master texture list.  This is automatically calculated when re-importing materials.
  - `ani_uv_scroll_slot`: A pointer to a uv-scrolling animation slot in the animation target table.  Set to `-1` if not animated (most common).
  - `ani_sprite_sheet_slot`: A pointer to a sprite sheet (aka flipbook) animation slot in the animation target table.  Set to `-1` if not animated (most common).
  - `shader_type`: standard toon shader is 8, eye shader is `1`.  Other types unknown.
  - `render_pass`: generally `0`.
  - `unused`
- `mat_params`: Most of these are `0` or `1` for disable or enable, although I have no idea with 'local_z_pass'
  - `fog`
  - `shadow_target`
  - `projection_target`
  - `local_z_pass`
  - `water_reflect`
  - `glow`
  - `stencil_order`
  - `outline`
  - `highlight_target`
  - `invisible`
  - `casts_shadow`
- `shader_params`: These are probably different for the different shader types, the following are for type `8` (Z/B toon shader, the standard Z/B shader).
  - `toon_ramp_row`: The toon ramp texture row used.  Each toon ramp texture is comprised of many ramps, each ramp is on its own row.
  - `toon_color_preset`: This picks a set of shading (light and color) adjustments from a catalog of presets.  For Berseria, there are four preset files, and the game picks the lighting environment based on the map / script:
    - 0: `TL_TOON_COLOR_PRESET.TOTONB` (presumably uses `TL_TOON_TEXTURE.TOTEXP_P`)
	- 1: `TL_TOON_COLOR_PRESET_INDOOR.TOTONB` (presumably uses `TL_TOON_TEXTURE_INDOOR.TOTEXP_P`)
	- 2: `TL_TOON_COLOR_PRESET_CLOUDY.TOTONB` (presumably uses `TL_TOON_TEXTURE_CLOUDY.TOTEXP_P`)
	- 3: `TL_TOON_COLOR_PRESET_NIGHTMARE.TOTONB` (presumably uses `TL_TOON_TEXTURE_NIGHTMARE.TOTEXP_P`)
  - `rim_light_row`: The rimlight ramp texture row used.  The rimlight ramp texture `TL_RIMLIGHT_TEXTURE.TOTEXP_P` is comprised of many ramps, each ramp is on its own row.
  - `unk03`
  - `unk04`
  - `maybe_alpha_test`: Unknown, but in Velvet's materials is `0` on opaque materials and `1` on alpha materials.
  - `mat_type`: Unknown, name taken from Xillia.  Probably unused.
  - `use_specular_tex`: `1` if an `_S` material is present otherwise `0`, so probably flag to enable specular map.
  - `specular_red`: Float, usually `1.0`, multiplied by the red color on the `_S` texture
  - `specular_green`: Float, usually `1.0`, multiplied by the green color on the `_S` texture
  - `specular_blue`: Float, usually `1.0`, multiplied by the blue color on the `_S` texture
  - `specular_power`: Specular exponent
  - `unk12`:
  - `unk13`:
  - `unk14`:
  - `enable_env_map`: `1` if an enviromental map (e.g. `MAP_CMN_ENVMAP_000`) is present otherwise `0`, so probably flag to enable enviromental map.
  - `env_map_strength`: Float, usually `0.5`, multiplied by the alpha on the `_S` texture.  Ignored if `enable_env_map` is `0`.
- `vshader_keys` and `pshader_keys` are used to select specific shader variants.  For example, `['pshader_keys'][3] == 1` will generally select a shader built with capability for alpha testing.

## Modifying the material without changing it

To change textures, see [the basic modding tutorial](https://github.com/eArmada8/berseria_model_tool/wiki/Basic-Modding-Tutorial#basic-texture-replacement).  Note that if you are not changing the shader parameters, then you can change the textures but NOT the texture slots.  (*e.g.* If the material expects a specular map, you *must* provide one.)  You cannot simply remove the slot and you cannot add new slots, unless you change the parameters (e.g. `use_specular_tex`).

To change the tuneable parameters, simply modify the numbers.  Send `specular_power` into the stratosphere if you like.  We do not know what the valid ranges are for each parameter.  Experiment, or look at other models / materials.

## Adding a new material

Adding a new material allows you to define a new look, or have a new mesh with its own unique texture.  Simply copy a material section and add it to the end of the list (be sure to follow JSON formatting), and give it a unique name.  *IMPORTANT: Adding an animated material is not yet supported.  Be sure `ani_color_slot`, `ani_uv_scroll_slot` and `ani_sprite_sheet_slot` are all set to `-1` or there is a good chance your model will crash the game upon loading!*

Note that the shader you get is a combination of `vshader_keys` / `pshader_keys` and the number of textures.  Therefore, it is often better to find a material you like and copy the whole thing, changing the texture names, instead of attempting to change the parameter values.

## Understanding the textures

The textures in Tales of Symphonia are the most straightforward, as most materials only have a single texture, the color texture.  The alpha channel is used for transparency.

*Note:* Some materials have two textures.  In this case, the second texture is either a lightmap / detail map that is multiplied with the first texture, or in other cases the first texture is a pure alpha map and the second texture contains the color information and possibly more alpha information.  I didn't have any examples of this.

![](https://github.com/eArmada8/berseria_model_tool/blob/main/doc/materials_tutorial_img/01_01.png)

Tales of Berseria and Tales of Zestiria, on the other hand, have 3 textures for the typical toon shader configurations.  They generally share the same name, except for a `_C`, `_D` and `_S` suffix.

For example, this is from Velvet's model in Tales of Berseria, here is `CHR_VEL_HUM_000_CHEST0_C.totexb_d`.  The `_C` texture serves the same purpose for both Berseria and Zestiria, which is the standard color map.  If there is transparency, it will be stored on this texture's alpha channel.

![](https://github.com/eArmada8/berseria_model_tool/blob/main/doc/materials_tutorial_img/01_02.png)

The `_D` map in Berseria is two textures in one; one texture is on the RBG channels and the other is on the alpha channel.

![](https://github.com/eArmada8/berseria_model_tool/blob/main/doc/materials_tutorial_img/01_03.png)

You can separate the textures in [Paint.NET](https://paint.net/download.html) using the [Color Matrix plugin](https://forums.paint.net/topic/27423-color-matrix-adjustment-plugin/).

Here is the texture on the RGB channels.  The RGB channels on the `_D` texture is a shadow tint texture.  It applies a subtle color to the surface appearance when in the shade.

![](https://github.com/eArmada8/berseria_model_tool/blob/main/doc/materials_tutorial_img/01_04.png)

Here is the texture on the alpha channel.  The alpha channel on the `_D` texture is a *light bias* map.  Dark areas of the texture map push the surface appearance towards shadow and light areas push the surface appearance toward lit.

![](https://github.com/eArmada8/berseria_model_tool/blob/main/doc/materials_tutorial_img/01_05.png)

*NOTE:* In Tales of Zestiria, the red channel on the `_D` texture is the light bias map.  The green, blue and alpha channels are ignored, and there is no shadow tint texture.

The `_S` map in Berseria is also two textures in one; one texture is on the RBG channels and the other is on the alpha channel.  *Note: I doubled the texture size for illustrative purposes only, that is why the texture is blurry.*

![](https://github.com/eArmada8/berseria_model_tool/blob/main/doc/materials_tutorial_img/01_06.png)

Here is the texture on the RGB channels.  The RGB channels on the `_S` texture is a standard specular map (color and intensity).

![](https://github.com/eArmada8/berseria_model_tool/blob/main/doc/materials_tutorial_img/01_07.png)

Here is the texture on the alpha channel.  The alpha channel on the `_D` texture is a *reflective* map (metallicity).  Bright areas of the map cause the surface to reflect light, similar to shiny metal.

![](https://github.com/eArmada8/berseria_model_tool/blob/main/doc/materials_tutorial_img/01_08.png)

*NOTE:* In Tales of Zestiria, the RGB channels on the `_S` texture is also the specular map (color and intensity).  The alpha channel is ignored, and there is no reflective map.

