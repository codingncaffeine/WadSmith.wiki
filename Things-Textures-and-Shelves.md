# Things, Textures and Shelves

The **Textures** and **Objects** tabs on the right are shelves of pictures. Drag anything from a shelf onto the plan or the 3D view.

## Both shelves

- **Search by name...** shows only what has those letters in its name, such as "door" or "brown".
- The drop-down above the pictures chooses a group.
- Point at a picture to read about it.

## Textures

Groups: **All**, **Used in this map** (the pictures on this map's walls, floors and ceilings), **Walls**, **Floors and ceilings** and **Your pictures**. A texture is a picture on a wall, floor or ceiling.

- Drop a picture on a wall, a floor or a ceiling, on the plan or in the 3D view.
- The chooser above the shelf shows the textures of your other games WadSmith found. Drop one and it is copied into this project, in its own colours. The project remembers where each came from.
- The textures of your add-ons (a texture pack such as OTEX) are among the game's own, and the monsters and objects they define are on the Objects shelf; see [Projects and Files](Projects-and-Files).
- **New rooms look like** (at the top of the tab) chooses the look of new rooms. See [Building Rooms](Building-Rooms).
- You can also type a texture name in the Inspector, under **Texture**, **Upper texture**, **Floor texture** and the like.

## Objects

An object (thing) is a monster, item or decoration. Groups: **All**, **Monsters**, **Weapons**, **Ammunition**, **Health**, **Armor**, **Keys**, **Power-ups**, **Decorations**, **Player starts**, **Markers** and **Prefabs**. Point at one for its name, class and editor number.

- Drag one onto the floor of a room to place it. Without Shift it lands on the grid; hold Shift to put it exactly where you drop it.
- In the 3D view, drop objects on a floor. Prefabs go on the plan only.
- With Show classic names on, this tab is called Things.
- If sound is available, pointing at a monster plays the sound it makes when it sees you, and an item plays its pickup sound. You can switch this off in [Preferences](Preferences).

## Facing

Select an object. **Facing** in the Inspector is in degrees: 0 faces east, 90 north. On the plan, drag the knob that appears to turn it; it snaps to the eight directions, or turns freely with Shift.

## Arranging several objects

Select two or more objects and the Inspector offers **ARRANGE THE OBJECTS**:

- **Line them up on** the leftmost, middle, rightmost, lowest or highest.
- **Space them evenly** (three or more).
- **Arrange in a ring**, facing in or out, with **Ring reach**.
- **Arrange in a grid**, with **Grid columns** and **Grid spacing**.

## Difficulty flags

Each object has **Appears on Easy** (the two easiest difficulties), **Appears on Normal** and **Appears on Hard** (the two hardest). Switch one off to keep the object off that setting. **Deaf** makes a monster wait until it sees the player instead of coming when it hears shots. **Height above floor** is for things that float or hang. In Hexen an object also has **For the Fighter**, **For the Cleric** and **For the Mage**: the heroes it is in the map for, since Hexen gives each its own weapons and pieces.

The Guide chapter "Monsters, items and difficulty" practises this; see [Learning Tools](Learning-Tools).

## The whole wall, or just a section

A texture dropped on a wall covers the **whole straight wall**, including the pieces a door, a window or a switch cut it into (a switch keeps its own picture). Hold **Shift** as you let go and it covers just **a section as wide as the picture**, where you dropped it: good for a sign, a panel or a light set into a long wall. While you drag, the plan outlines what will change and the hint at the bottom says which.

To change just some walls or floors, pick them first in the 3D view: click one and **Shift+click** the others. A texture let go on any of them goes on all of them and nothing else, and they stay picked; the Inspector's **Texture** (for walls) or **Floor picture** and **Ceiling picture** (for floors) set them the same way, and **Delete** deletes them.

## Free community assets

After your games, the chooser lists free sources: Realm667's monsters, weapons, items and props on the Objects shelf, the community's texture packs on the Textures shelf, and Freedoom and Blasphemer while you do not have them. Drag one in and it is downloaded and copied into your project with its credits. See [Free Community Assets](Free-Community-Assets).

## Things from your other games

Above each shelf, the game chooser picks whose things it shows: this map's own game, or any other game WadSmith found on your computer. Textures and floors from another game are copied into your project when you use them, in their own colours. Decorations and pickups from Heretic, Hexen and Strife drag onto the map like your game's own: their pictures and sounds are copied into the project the first time, and GZDoom plays them as they behave in their own game. A map with things from other games plays in GZDoom only.

Duke Nukem 3D counts as one of your games when WadSmith finds its DUKE3D.GRP (put its folder among your game folders): its art shows under the chooser as tiles named DK and their number, and a tile you use is copied into your project.

Quake counts as one of your games when WadSmith finds its first PAK file (id1/PAK0.PAK; the full game's PAK1.PAK beside it is read too): its wall textures show under the chooser, each under a short name starting with Q, and a texture you use is copied into your project. Its skies and liquids are its own engine's effects and are left out.
