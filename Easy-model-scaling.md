# Easy model scaling

For some mods, model scaling may be helpful.  The game engine actually makes it very easy to change the size of a model, in a way that animations remain compatible with that model.  Note that the model appears to be the same size in Blender, and models exported with berseria_export_model.py will remain normal sized.  Only the appearance in game will be different.

The process is simplest for Tales of Symphonia, so we will go over that first.  [Below](#tales-of-zestiria-and-tales-of-berseria) is the process for Tales of Zestiria and Tales of Berseria.

*NOTE: This method is easy but comes with some caveats.  Physics are at the same intensity so the effect is extra strong for smaller scales and vice versa.  The collision sphere and camera eye-level remain the same as well.  In general, the effect is not noticeable, but this depends on the magnitude of the scaling.*

It is ideal to keep scaling to within 20%, but of course for the sake of the tutorial I will make massive changes.

## Tales of Symphonia

Let's make Lloyd huge!

![](https://github.com/eArmada8/berseria_model_tool/blob/main/doc/model_scaling_img/01_01.png)

In Tales of Symphonia, the entire model skeleton is inside the model file itself, so we can just edit the values directly.  Use berseria_model_export.py to [export the model](https://github.com/eArmada8/berseria_model_tool/wiki/Basic-Modding-Tutorial#obtaining-and-decompiling-a-model) (in this case `LLOYD000_OBJ000.TOMDLB_D`/`LLOYD000_OBJ000.TOMDLP_P`), then go into the `LLOYD000_OBJ000` folder with all the meshes and metadata.

Inside is `ani_default_info.json`, open that with a JSON editor or Notepad / text editor.  (I use Notepad++, but if you are inexperienced in directly editing JSON then I recommend a dedicated editor like [JSON Editor Online](https://jsoneditoronline.org/).

The very first entry is the root scale:

```
[
    {
        "type": 3,
        "target": 1,
        "category": 0,
        "vector": [
            1.0,
            1.0,
            1.0
        ]
    },
...
```

Let's change the scale vector from `[1.0,1.0,1.0]` to `[1.5,1.5,1.5]`, which is a 50% increase in all dimensions.

```
[
    {
        "type": 3,
        "target": 1,
        "category": 0,
        "vector": [
            1.5,
            1.5,
            1.5
        ]
    },
...
```

Save the changes, then [repack the model](https://github.com/eArmada8/berseria_model_tool/wiki/Basic-Modding-Tutorial#re-compiling-the-model-and-loading-it-into-the-game) with berseria_import_model.py.  [Insert the model into the game](https://github.com/eArmada8/berseria_model_tool/wiki/Basic-Modding-Tutorial#changes-to-the-basic-tutorial-for-tales-of-symphonia) and Lloyd should be large, just as above!  (This only changes Lloyd's default costume outside of battle - you will need to also modify his battle costume to see the same change in battle.)

## Tales of Zestiria and Tales of Berseria

The concept of scaling the root node is exactly the same for Tales of Zestiria and Tales of Berseria, but the root node now exists in an external skeleton.  We will need to scale that node instead.  *Note that if multiple characters share the same external skeleton, then they will all be scaled!*  On the plus side, that means that all the alternate costumes will be scaled at once.

Because berseria_export_model.py is not written to extract and modify external skeletons, we will use a custom script for this purpose: [berseria_modify_model_ani_default.py](https://github.com/eArmada8/berseria_model_tool/raw/refs/heads/main/misc/berseria_modify_model_ani_default.py).

*Note: This script also works for Tales of Symphonia.  It just isn't necessary for that game.*

Put this in a folder with the skeleton.  For this tutorial, we will modify Velvet.  Her skeleton is `CHR_BONE_LAI_ALL_000_MI.TOMDLB_D`.

Drag `CHR_BONE_LAI_ALL_000_MI.TOMDLB_D` onto `berseria_modify_model_ani_default.py` if you are on Windows, or better yet use the command line (so you can see if there are errors).

```python berseria_modify_model_ani_default.py CHR_BONE_LAI_ALL_000_MI.TOMDLB_D```

It will prompt you, and ask if you would like for it to dump the animation default data.  Type `y` to continue.  It should create a file called `CHR_BONE_LAI_ALL_000_MI.TOMDLB_D_new_ani_default_data.json`.

Edit this file with a JSON editor like [JSON Editor Online](https://jsoneditoronline.org/).

Again, look for the first entry, which is scale on the `ABONE` node (target 10514 in both Zestiria and Berseria), which is the root node of all character models.

```
[
    {
        "type": 3,
        "target": 10514,
        "category": 0,
        "vector": [
            1.0,
            1.0,
            1.0
        ]
    },
...
```

Just as above, change the scale in all three dimensions.

Drag `CHR_BONE_LAI_ALL_000_MI.TOMDLB_D` onto `berseria_modify_model_ani_default.py` again if you are on Windows, or use the command line.

```python berseria_modify_model_ani_default.py CHR_BONE_LAI_ALL_000_MI.TOMDLB_D```

This time it will incorporate the changes into the .TOMDLB_D file.  [Insert the modified file into the game.](https://github.com/eArmada8/berseria_model_tool/wiki/Basic-Modding-Tutorial#re-compiling-the-model-and-loading-it-into-the-game)

Here on the left you can see Velvet at a scale of 1.5, and on the right 0.6.

![](https://github.com/eArmada8/berseria_model_tool/blob/main/doc/model_scaling_img/02_01.png)

## Note about modifying the bind pose

Note that you can modify any bone this way, not just the root!  You need to find the target, channel and category that you want to modify, then just change the vector.

The channel, or `type`, is the first value in the struct.
- 3 (0x00003) is scale
- 65556 (0x10014) is rotation
- 131075 (0x20003) is translation.
- There are others; some we know from the Xillia remaster, e.g. 0x80001 for visibility.

The target is the node or object that is animated.  Look in skeleton.json (or the full skeleton when using external skeletons, e.g. CHR_VEL_HUM_000_full_skeleton.json) to see the names and target numbers.  For example, the root node in Symphonia is `1` and in Zestiria / Berseria is `10514`.

The category is `0` for regular nodes, `1` for a constraint set (I think) and `2` is for physics bones.  When altering the bind pose, it is best to modify only `0` nodes.  (Two vectors can share the same target in the same model, if they are in different categories.)