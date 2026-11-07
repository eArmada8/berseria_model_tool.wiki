# Texture expansion for merging meshes

Time for a Symphonia-specific tutorial!  Well, this technique can be used with any game, but it is particularly useful in Tales of Symphonia because previously we were unable to add new meshes and textures to a model.  So unless we are completely replacing one mesh with another, learning to combine two meshes and two textures into one of each is an important skill.

*Note: Meshes and materials can now be added, so this skill is less important.  But it's still sometimes useful, so I will leave this tutorial up.*

Today we will be making this mod:

![](https://github.com/eArmada8/berseria_model_tool/blob/main/doc/texture_expansion_img/01_01.png)

In her basic outfit (left), Collette wears her hair down, but in her Fair Lady costume (right), she has a braid:

![](https://github.com/eArmada8/berseria_model_tool/blob/main/doc/texture_expansion_img/01_02.png)

I will want to keep the hair from her base costume, and the dress / body from her Fair Lady costume:

![](https://github.com/eArmada8/berseria_model_tool/blob/main/doc/texture_expansion_img/01_03.png)

The first problem is that each uses a different texture, and we need to be able to use both textures:

![](https://github.com/eArmada8/berseria_model_tool/blob/main/doc/texture_expansion_img/01_04.png)

We will therefore create a larger texture that has both textures (so no detail is lost), and remap our UV coordinates so that they match the new texture.  This is what our goal is:

![](https://github.com/eArmada8/berseria_model_tool/blob/main/doc/texture_expansion_img/01_05.png)

You want to know how to get a model into Blender and through the compilation process in the first place.  Please try [this tutorial](https://github.com/eArmada8/berseria_model_tool/wiki/Basic-Modding-Tutorial) at least once, then come back.  Also install the following two plugins: [blender_lock_groups_with_vgmap.py](https://github.com/eArmada8/misc_kiseki/raw/main/vgmaps/blender_lock_groups_with_vgmap.py) and [blender_delete_empty_vertex_groups.py](https://github.com/eArmada8/misc_kiseki/raw/main/vgmaps/blender_delete_empty_vertex_groups.py) (Right Click, Save As)

## Texture expansion

The first decision is which costume to mod!  I have decided that my mod will replace her default costume, which means I will be replacing `COLLET000_OBJ000.TOMDLB_D`/`COLLET000_OBJ000.TOMDLP_P` and the `COLLET000_PIC000_PIC000.TOTEXB_D`/`COLLET000_PIC000_PIC000.TOTEXP_P` texture (rather than the fair lady model `COLLET001` and its textures).  Therefore, I will call her Fair Lady dress the *donor* mesh, and her base outfit the *recipient* mesh (same for the textures).

*Note: Tales of Symphonia has a separate model for combat, so when you are done with this tutorial, you will want to modify that model as well to match.*

First be sure the two textures you are combining are both the same size.  (They do not have to be the same size, but it makes the math *much* easier.)

I will be using Paint.NET to combine the textures.  I chose to start with the recipient texture, `COLLET000_PIC000_PIC000` first, but it doesn't matter which.  Open `COLLET000_PIC000_PIC000.dds` and expand the canvas *upward* (Image menu -> Canvas size or press `Ctrl-Shift-R`).  Here I am going from a height of 256 to 512, which makes room for the other 256x256 texture.

![](https://github.com/eArmada8/berseria_model_tool/blob/main/doc/texture_expansion_img/02_01.png)

*Note:*  We will always expand a texture *upward* or *leftward*, to take advantage of a quirk of Paint.NET - it always pastes an image into the upper left.  This way, we will never have to manually move images into the right position.

Drag the donor texture, `COLLET001_PIC000_PIC003.dds`, onto the image window, and when Paint.NET asks, pick "Add Layer."

![](https://github.com/eArmada8/berseria_model_tool/blob/main/doc/texture_expansion_img/02_02.png)

You will see that the donor image is pasted perfectly above the first.

![](https://github.com/eArmada8/berseria_model_tool/blob/main/doc/texture_expansion_img/02_03.png)

Save over the original image as a BC1(DXT1) .dds texture.  (or save in a new place, but it should have the same file name as the donor texture!)  It will ask if you want to Flatten the image, say yes.

Use `dds_to_zestiria_totexp_p.py` to create your new replacement recipient texture, `COLLET000_PIC000_PIC000.TOTEXB_D`/`COLLET000_PIC000_PIC000.TOTEXP_P`.

## Remapping UVs in Blender

### Consolidating the UV map before remapping

While you can do the following steps with just gray models in Blender (as the basic modding tutorial teaches you to do), this will be much easier if you can see the textures in Blender.  For that, we will use the .glb files to get textures.  Grab the textures you need (`COLLET000_PIC000_PIC000.TOTEXB_D`/`COLLET000_PIC000_PIC000.TOTEXP_P` and `COLLET001_PIC000_PIC003.TOTEXB_D`/`COLLET001_PIC000_PIC003.TOTEXP_P`), turn them into .dds files and put them in a `textures` folder alongside the .glb files.  In other words, if `COLLET000_OBJ000.TOMDLB.glb` is in `my_work_folder/` then the textures should be in `my_work_folder/textures/`.

*Note: The following steps will be repeated for both the recipient and donor meshes, but I will only be showing the recipient.*

Import `COLLET000_OBJ000.TOMDLB.glb` (donor), and delete it from the workspace.  (The materials will still be in memory.)  Now when you import `02_COLLET000_OBJ000_MS00SHAPE.vb` (donor), you can assign it to the correct material, `COLLET000_OBJ000_MT00`.  (If you are not sure which material is correct, you will find all the material assignments in `COLLET000_OBJ000/mesh_info.json`.)

![](https://github.com/eArmada8/berseria_model_tool/blob/main/doc/texture_expansion_img/03_01.png)

Before we start to remap the UVs onto the new texture, first we should remap the UVs onto the old texture so that everything is over the texture itself.

Go into the UV Editing workspace.  You will see a split screen with the 2D viewport on the left (with the texture) and the 3D viewport on the right (with the model).  The model on the right is already in edit mode, but you will want to zoom out a bit and Select All (press `A`) so that the UVs show up on the left.

![](https://github.com/eArmada8/berseria_model_tool/blob/main/doc/texture_expansion_img/03_02.png)

*Note: I will be using X-coordinate and Y-coordinate instead of the proper terms U-coordinate and V-coordinate, because Blender labels them X and Y.*

Notice that 3/4 of the UVs aren't even on the texture?  They are taking advantage of texture wrapping, but that will be a challenge for us, so let's move everything onto the texture first.  We will start with all the coordinates hanging below the texture.  Select those.  Once they are selected, take note of the current Y-coordinate of the selection, which is `-0.257365`.  (If you do not see the sidebar, press `N` to make it appear.)

We want to move it up by 1, so if we add `-0.257365` to `1.0` then we should get `0.742635`.  Type `0.742635` into the box and press enter.

![](https://github.com/eArmada8/berseria_model_tool/blob/main/doc/texture_expansion_img/03_03.png)

Repeat the exact same process with the coordinates on the left.  Select all the left UVs that are not on the map, and increase their X coordinate by 1.

![](https://github.com/eArmada8/berseria_model_tool/blob/main/doc/texture_expansion_img/03_04.png)

Now you can see everything is correctly over the texture map!

![](https://github.com/eArmada8/berseria_model_tool/blob/main/doc/texture_expansion_img/03_05.png)

### Remapping onto the new expanded texture

Now we can move the UV map to our new expanded texture.  In the Shading workspace, let's change the texture from the old texture to our new one.  First though, we need to unpack the texture assignment from the .glb assignment.  Click the unpack button on the image panel and click "Use file in original location."  (Sorry I did not take a picture of where that button is, but it's the exact same place as the Open Image button in the next screenshot.)

![](https://github.com/eArmada8/berseria_model_tool/blob/main/doc/texture_expansion_img/04_01.png)

After you unpack, the unpack button will turn into the Open Image button.  Press that same button again, and it will ask you what texture you want to use.  Choose your new expanded texture.

![](https://github.com/eArmada8/berseria_model_tool/blob/main/doc/texture_expansion_img/04_02.png)

As you can see, the UVs do not match at all!

![](https://github.com/eArmada8/berseria_model_tool/blob/main/doc/texture_expansion_img/04_03.png)

They are strected over the entire texture, because UVs are stored as fractional coordinates.  (0% is at the botton left, 100% is the top right, regardless of texture size.)

![](https://github.com/eArmada8/berseria_model_tool/blob/main/doc/texture_expansion_img/04_04.png)

We will need to shrink it back to the correct height (50% of the current height), but before we do, we must first note down the current Y coordinate of the texture.  Select all the coordinates, and note down the Y-coordinate (here you can see it is `0.520486`).

![](https://github.com/eArmada8/berseria_model_tool/blob/main/doc/texture_expansion_img/04_05.png)

Use the Scale tool, and drag on the green bar so that it scales only on the Y coordinate.  Type in `0.5` (without letting go of the mouse button) and the scale value will lock to 50%.

![](https://github.com/eArmada8/berseria_model_tool/blob/main/doc/texture_expansion_img/04_06.png)

Now we need to move it to the bottom.  Notice that the Y-coordinate changed when we scaled - that's why we needed the original!  (remember it was `0.520486`).  Divide the original value before scaling by half (half of `0.520486` is `0.260243`), and change the Y-coordinate to that value.  The coordinates should now be perfectly aligned on the bottom half!

![](https://github.com/eArmada8/berseria_model_tool/blob/main/doc/texture_expansion_img/04_07.png)

As you can see, the model looks just as it did before, but now it is using our combination texture.

![](https://github.com/eArmada8/berseria_model_tool/blob/main/doc/texture_expansion_img/04_08.png)

[Repeat the above steps for the donor mesh](#consolidating-the-uv-map-before-remapping).  You may want to hide the recipient mesh for visibility reasons.

This time we are aiming for the top instead of the bottom.  The original Y-coordinate of the second mesh was `0.559008` before scaling, so we will divide `0.559008` by `2` and add `0.5`, which will be `0.779504`.

![](https://github.com/eArmada8/berseria_model_tool/blob/main/doc/texture_expansion_img/04_09.png)

Both meshes are now using the same expanded texture!

## Joining the meshes

### Checking weights

Since we are joining one Colette mesh to another, this should be straightforward, but still let's make sure the donor mesh is using any bones that are missing on the recipient's bone palette before we join the meshes.

*Note: Blender will not stop you from transferring the mesh without fixing weights, and you will not see the problem until you attempt to push the model into the game.  Do not skip these steps!*

![](https://github.com/eArmada8/berseria_model_tool/blob/main/doc/texture_expansion_img/05_01.png)

Above you can see that I have already deleted the body from her recipient mesh and the head from her donor mesh, so they look ready to merge.  If the donor mesh uses any bones that are not on the recipient mesh however, the vertices will not be animated correctly (and will likely fly off the screen), so we need to verify that is not the case.  Selecting the donor mesh in object mode, let's first find and get rid of any vertex groups we cannot use

Before scanning for missing groups, go ahead and delete any unneeded groups. In object model, go to Object Data Properties in the sidebar (accessed via the upside down green triangle icon) on the side bar, vertex groups, and select `Delete empty (unlocked) vertex groups` (this is one of the plugins linked at the top of the page).

![](https://github.com/eArmada8/berseria_model_tool/blob/main/doc/texture_expansion_img/05_02.png)

Now, we will look for any vertex groups utilized by the donor mesh that is not available in Collette's main costume armature. Go to the same menu and select `Lock groups using VGMap` (this is the other plugin linked at the top of the page).

![](https://github.com/eArmada8/berseria_model_tool/blob/main/doc/texture_expansion_img/05_03.png)

Select `02_COLLET000_OBJ000_MS00SHAPE.vgmap` (recipient mesh's vgmap) which is the map of the mesh we will be merging into.

![](https://github.com/eArmada8/berseria_model_tool/blob/main/doc/texture_expansion_img/05_04.png)

Any group we can successfully transfer is locked, and any we cannot is unlocked (missing from the recipient bone palette).  Thankfully every group is locked!

![](https://github.com/eArmada8/berseria_model_tool/blob/main/doc/texture_expansion_img/05_05.png)

If any groups are missing (not locked), you will have to do a weight transfer; Blender cannot successfully automatically reassign the vertex groups.

If only a few groups are missing, you can use [this method](https://github.com/eArmada8/kuro_mdl_tool/wiki/Transferring-a-costume-from-one-character-to-another#preparing-for-manual-weight-transfer) to remove them and transfer their weights to ancestral groups.  (Tutorial from a different game but the process is identical, warning a swimsuit is involved.)

If you need to completely transfer weights from the base model (for example the mesh you are using is newly made, or from another source entirely), the easiest way to process is do to an automatic weight transfer.  We will deal with this in the next section!

Since we have 100% compatibility though (no missing groups, all the groups were locked), we can now proceed to joining the donor body to Collette's base costume (recipient mesh, or what remains of it).  Unlock all the vertex groups before proceeding (same Object Data Properties sidebar menu -> Unlock All).

In object mode, in the Outliner, select the donor mesh `05_COLLET001_OBJ000_MS00SHAPE.vb` (click) then select the recipient mesh `02_COLLET000_OBJ000_MS00SHAPE.vb` (ctrl-click).  Join the meshes (Object menu -> Join, or press Ctrl-J).

![](https://github.com/eArmada8/berseria_model_tool/blob/main/doc/texture_expansion_img/05_06.png)

`05_COLLET001_OBJ000_MS00SHAPE.vb` (donor) is now gone from the Outliner, and all of its data has been transferred into `02_COLLET000_OBJ000_MS00SHAPE.vb` (recipient).  ***Be absolutely sure you merged in the correct direction! A->B is NOT the same as B->A!***

Let's join the head to the neck.  Select all the triangles around the seam in Edit mode.  (It's actually easier to select the edges *before* you Join the meshes.  I hit Undo (`Ctrl-Z`) a few times so that I could select the faces at the edge of each mesh while they were still separated, then I joined the meshes.)  After you have selected the faces, merge the overlapping vertices (Mesh menu -> Merge -> By Distance or press `M`).

![](https://github.com/eArmada8/berseria_model_tool/blob/main/doc/texture_expansion_img/05_07.png)

Time to test the mod!  Export your newly merged `02_COLLET000_OBJ000_MS00SHAPE.vb`, overwriting the original.

[Re-compile the model and insert it into the game](https://github.com/eArmada8/berseria_model_tool/wiki/Basic-Modding-Tutorial#changes-to-the-basic-tutorial-for-tales-of-symphonia).  Be sure to insert both the model and the texture!  There should be four files that you are replacing: `COLLET000_OBJ000.TOMDLB_D`, `COLLET000_OBJ000.TOMDLP_P`, `COLLET000_PIC000_PIC000.TOTEXB_D`, and `COLLET000_PIC000_PIC000.TOTEXP_P`.  If all went well, you have a working mod!

![](https://github.com/eArmada8/berseria_model_tool/blob/main/doc/texture_expansion_img/05_08.png)

## Automatic weight transfer (and adding a third texture)

Let's also give Collette a pair of sunglasses.  Here I am going to use sunglasses from Tales of Berseria.  I am using `ATT_GLAS_DARK00.TOMDLB_D`/`ATT_GLAS_DARK00.TOMDLP_P`, which uses the texture `ATT_GLAS_DARK00_C.TOTEXP_P`.

![](https://github.com/eArmada8/berseria_model_tool/blob/main/doc/texture_expansion_img/06_01.png)

*NOTE: `00_ATT_013_GLAS_SQU0SHAPE0.vb` and `01_ATT_013_GLAS_SQU0SHAPE0.vb` together make the sunglasses.  They use the same texture, so I just joined `01_ATT_013_GLAS_SQU0SHAPE0.vb` to `00_ATT_013_GLAS_SQU0SHAPE0.vb` before proceeding.

### Adding a third texture

The following steps are probably familiar by now!  I'm expanding our expanded texture to the left, allowing me to add two more textures.  (I will only add one.)

*Note: The steps above still apply; you always want to expand upward or leftward to make pasting easy, and you want the new texture to be the same size as the texture you are expanding.*

The sunglasses texture started at 128x128, and the texture I'm adding into is 256x512.  To make this easier, *first* I resized the sunglasses from 128x128 to 256x256, then *second* I expanded the texture upward to become 256x512 (notice the top is empty in the picture below).  If I wanted to insert a 4th texture, I'd do so at this step.

Once I have a 256x512 third texture, then I expand the 256x512 double texture from above *leftward* and paste in the new texture - now I have a triple texture!

![](https://github.com/eArmada8/berseria_model_tool/blob/main/doc/texture_expansion_img/06_02.png)

This time we shifting the UV coordinates *rightward* but the calculations are the same.  Save the X-coordinate this time (instead of Y), then scale horizontally by 0.5, and shift to the right using the same calculation as shifting upwards (divide by half, add 0.5).

![](https://github.com/eArmada8/berseria_model_tool/blob/main/doc/texture_expansion_img/06_03.png)

Repeat the above steps for the sunglasses, shifting both downward (scale vertically 50% and dividing the original Y by 0.5) and leftward  (scale horizontally 50% and dividing the original X by 0.5).

### Assigning vertex weights

Because the sunglasses came from Berseria, I have no expectation that any of the vertex groups will match.  (In this case, there are no groups to begin with!)  We will need to assign all new groups.

The most common way to do this is to let Blender remap all the weights.  Here I have used Edit mode to move (and resize) the sunglasses so that they fit on her face.  (I have the face hidden, but of course I unhid the face while positioning the glasses.)

Select the glasses and delete all the existing vertex groups.

Go into Weight Paint mode.  Now click on the mesh you want to transfer from (her body), so that it is outlined in red.  Transfer the weights (Weights menu -> Transfer Weights).

![](https://github.com/eArmada8/berseria_model_tool/blob/main/doc/texture_expansion_img/06_04.png)

By default, it only transfers the active group, which is not useful to us.  Change `Source Layers Selection` to `By Name` (so that all the weights are transferred and change `Vertex Mapping` to `Nearest Face Interpolated` (it will attempt to recalculate the weights so that they are smooth along the underlying mesh).

![](https://github.com/eArmada8/berseria_model_tool/blob/main/doc/texture_expansion_img/06_05.png)

*Optional:*  The above steps are what I do 99% of the time, *but* for the head accessories specifically (glasses, earrings, etc) I often assign the head weight at 100% influence because I do not want the glasses to sway with her hair.

So instead, start with an empty vertex group list, and manually add the head group (`BONE_ATAMA` for Collette).  Then, in Edit mode / Vertex selection mode, select every vertex.  Then make sure the Weight slider below the assign button is set to `1.000` and press Assign.  Now every vertex has a weight of 1.0 to `BONE_ATAMA`.  *Again, the above method works and this is optional, but I think it produces a better result specifically for head accessories!*

![](https://github.com/eArmada8/berseria_model_tool/blob/main/doc/texture_expansion_img/06_06.png)

Now you are ready to join the sunglasses to the recipient mesh!  Again, In object mode, in the Outliner, select the donor mesh `05_COLLET001_OBJ000_MS00SHAPE.vb` (click) then select the recipient mesh `02_COLLET000_OBJ000_MS00SHAPE.vb` (ctrl-click).  Join the meshes (Object menu -> Join, or press Ctrl-J).

![](https://github.com/eArmada8/berseria_model_tool/blob/main/doc/texture_expansion_img/06_07.png)

Export the mesh, and recompile the model.  Insert the model and the new texture, and you should have a new mod!

![](https://github.com/eArmada8/berseria_model_tool/blob/main/doc/texture_expansion_img/06_08.png)

### Bonus skill

Does leaving the upper left panel feel like a waste?  Let's find a way to use it, and make this yet a more unique mod!  I want to change the color of Collette's dress, but using recolor can be a pain with a lot of white and with her skin on the same panel as the dress.  So we can duplicate the dress texture and have the dress geometry use the new texture.

I used the Hue slider to change her dress texture color (Paint.NET -> Adjustments -> Hue / Saturation or press `Ctrl-Shift-U`) and then pasted it into the texture above.

I then selected the UVs for the dress and shifted them to the left.  (Since they were already on the panel on the right, I just shifted by 0.5 to move to the left (subtract 0.5 from the X-coordinate).

![](https://github.com/eArmada8/berseria_model_tool/blob/main/doc/texture_expansion_img/07_01.png)

Much quicker than trying to carefully recolor the texture so that skin remained intact while the dress changed color!

![](https://github.com/eArmada8/berseria_model_tool/blob/main/doc/texture_expansion_img/07_02.png)

*Note:* Don't forget, Tales of Symphonia has a separate model for combat, so you will want to modify that model as well to match.