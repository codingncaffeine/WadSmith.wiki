# Models, Pictures and Skies

You can bring your own models, pictures and skies into a map. Everything you bring in is copied into the project, so the map carries it when you share it. These features make the map GZDoom-only.

## 3D models

Click **Add a 3D model or picture...** on the **Objects** shelf, or drop a model file on the plan or the 3D view. WadSmith reads:

- OBJ, glTF and GLB, MD3 and IQM models. glTF models are taken as metres.
- Quake's MDL and MD2 models, in Quake's own colours, read from your own copy of Quake.

Each model becomes an object of its own under **Your models** on the Objects shelf. It is drawn as the model in the 3D view and in GZDoom. WadSmith also makes eight Doom-style pictures from it, for the plan and the shelf.

If a model was made facing another way, select it and use **Model faces** in the Inspector:

- **As it was made**
- **A quarter turn left**
- **Turned around**
- **A quarter turn right**

Every copy you have placed turns with it.

With Quake installed, choose Quake in the game chooser above the Objects shelf to place Quake's own models.

## Voxels and blocks

MagicaVoxel (.vox) and KVX voxel models come in as props the same way.

A set of block textures, with files named like NAME_top, NAME_side and NAME_bottom, becomes a cube one metre across.

## Pictures

Click **Add a picture or material...** on the **Textures** shelf. It takes PNG, JPEG, WebP, TGA and BMP pictures, and animated GIFs. Each one is a tile under **Your pictures**. Moving pictures play on the plan and in the 3D view, at their own pace.

You can also drop a picture file straight from your file manager onto a wall or into a room, on the plan or in the 3D view, or copy a picture anywhere and press **Ctrl+V** with a wall face or a room selected.

## Videos

A video (MP4, WebM, MKV, MOV or AVI) comes in the same ways as a picture. WadSmith takes its first ten seconds at ten frames a second, at most 320 pixels across, and it plays like a GIF. This needs ffmpeg installed; WadSmith says so if it is missing.

## Pictures as decorations

A picture or GIF given to **Add a 3D model or picture...** on the Objects shelf becomes a decoration: an object that shows the picture from every side, standing on its bottom edge. It waits under **Your pictures** on the Objects shelf. A tall picture stands 64 units tall; select a placed one and use **Stands** and **Blocks the way** in the Inspector to change every copy.

## Editing a picture in another program

Select a wall, floor or ceiling that shows one of your pictures. **Edit ... in another program** in the Inspector opens it in your usual picture program. Each time you save it there, WadSmith shows the new picture on the plan, in the 3D view and in the game.

Where you drop a picture decides how it lands:

- On a wall, it takes just the space its shape needs, once, like a poster. Drop it again on a wall it already covers and the rest of the wall stays plain.
- Hold **Shift** while dropping on a wall to cover a section.
- On a door or a floor, it fills the whole thing.

Three Inspector rows size a picture to cover a surface once:

- **Fit the picture to this wall**
- **Fit the floor picture to this room**
- **Fit the ceiling picture to this room**

## Materials

A PBR material set is a colour picture with normal, roughness, metal and occlusion maps. It comes in from the same **Add a picture or material...** button. GZDoom lights it as a material.

## Skies

Select nothing, so the Inspector shows the map settings. Then click **Make a sky from a 360° picture...**. Give it a panorama or an HDRI (.hdr) photograph, and it becomes the map's sky.

## A Wolfenstein 3D level

In the same map settings, **Bring in a Wolfenstein 3D level...** makes a map from a level of your own copy of Wolfenstein 3D.

## Sharing

Models, pictures, skies and materials live inside the project folder. Send the project and the map arrives with everything it uses. See [Projects and Files](Projects-and-Files).

See also [Sounds, Signs and Screens](Sounds-Signs-and-Screens), [Things, Textures and Shelves](Things-Textures-and-Shelves) and [Playing Your Map](Playing-Your-Map).
