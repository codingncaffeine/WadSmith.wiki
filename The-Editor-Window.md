# The Editor Window

The editor has a top bar, the plan and 3D view in the middle, a side panel on the right, and a status bar at the bottom.

## The top bar

- **< Start** - back to the start screen. Your changes are already kept.
- The project name and the map name.
- **Floors**, **Ceilings**, **Heights**, **Brightness**, **Lines** - how the plan is drawn. Floors and Ceilings show the textures. Heights colours every room by floor height, blue for low and red for high, so steps and pits stand out. Brightness paints every room in a grey as bright as its light, black for the darkest and white for the brightest. Lines shows only the walls, in the colours of the game's automap.
- **Play** with an arrow beside it - plays the map in GZDoom. The arrow offers **Play from here** and the difficulty. See [Playing Your Map](Playing-Your-Map).
- **Player** - shows the player's size at the pointer: green where the player fits, red where not, with red marks where the player cannot pass.
- **2D**, **Split**, **3D** - the layout (below).
- **Undo**, **Redo**, **Keep a version**, **Preferences**.

## The tools column

At the top left of the plan, one tool at a time:

| Tool | What it does |
| --- | --- |
| Select | Click a room, a wall, a corner or a thing to see it in the Inspector. Shift adds or removes. |
| Room | Drag to draw a room. |
| Door | Click the dashed line where two rooms meet: a door in a doorway, with wall either side of it on a wide opening; drag along the opening for a door of a chosen width. |
| Window | Drag along a wall, or click it. |
| Teleport | Click a room to step on, then the arrival spot. |
| Light | Click in a room. |
| Stairs | Drag from the bottom of a staircase to the top. |
| Measure | Drag a line to see the floors and ceilings along it as a cross-section. |

Below them is the **Mirror** button for symmetry. When a tool makes something that exists in the games' own maps, a **See one in...** button appears; see [Learning Tools](Learning-Tools). With **Show classic names** on, tool labels use the classic words.

## The plan (2D)

Scroll to zoom at the pointer. Drag with the middle or right mouse button, or hold Space and drag with the left, to move around. The arrow keys scroll the plan when nothing is selected, and move what is selected a grid step when something is (Shift: one unit). The + and - keys zoom, and Home shows the whole map.

While you draw a room corner by corner, each side shows its length, and the side to the pointer its angle too (0° is east, 90° north). While you drag corners or walls, the walls being stretched show their lengths.

Dashed lines join what is selected, or under the pointer, to what it works on: a switch or a line walked over to its door or lift, a teleporter to where it sends, an object with an action of its own to what that action works on, an action on objects to the objects with that id, and a patrol route or a camera's path from stop to stop.

## 2D, Split and 3D

- **2D** - the plan alone.
- **Split** - plan and 3D view side by side. Drag the line between them. What you select in one is selected in the other.
- **3D** - the 3D view alone. Tab switches to it and back. See [The 3D View](The-3D-View).

## The side panel

Four tabs:

- **Inspector** - what you selected and its settings. With nothing selected it shows **Explain this map**, the map settings, the project's add-ons and any groups.
- **Textures** - the game's textures, to drag onto walls, floors and ceilings.
- **Objects** - monsters, items, decorations and prefabs. With **Show classic names** on, this tab is called Things.
- **Versions** - this session's steps, and copies of the map WadSmith kept, each with a picture.

See [Things, Textures and Shelves](Things-Textures-and-Shelves) and [Projects and Files](Projects-and-Files).

## The status bar

- On the left, tips and what the pointer is over.
- Where the pointer is on the plan: how far east (x) and north (y). Click it, or press Ctrl+G, for **Go to a point**: type a point and press Enter, and the plan shows it in the middle. With the 3D view alone, the camera stands there instead.
- **What is this?** - point at anything to read what it is (Shift+F1).
- **Guide** - the Guide's chapters.
- **Problems** - shows "No problems" or the count; click to open the list. See [Problems, Progression and Balance](Problems-Progression-and-Balance).
- At the far right, "All changes kept" or "Keeping your changes...".

Ctrl+K opens the command palette from anywhere. In a project of several maps, **Next map** and **Previous map** in the palette go through the maps.

## Inspector rows

Select a room, a wall or an object and the Inspector lists its settings. A few of them:

- **Effect** (a room) is chosen from a list: None, Light flickers, Light flickers like fire, Light glows up and down, Light blinks fast, Light blinks slowly, the two "in step with others" blinks, Hurts a little (nukage), Hurts (slime), Hurts a lot (super slime), Hurts a lot and blinks, Hurts lava, Hurts more lava, Hurts and pushes east (lava), Hurts and ends the map when health runs low, Kills at once, Heals, Slippery (ice), Its door closes after 30 seconds, Its door opens after 5 minutes, and Lightning flashes (outdoors).
- An object has **In single player**, **In co-op** and **In deathmatch**. For GZDoom maps it also has **Friendly**, **Asleep until woken** and **Id**.
- A wall has **Shown on the map from the start** and **Blocks sound**. A monster hears through one such wall but not two. For GZDoom maps a wall also has **Blocks players**.
- **Raw fields…**, under any one wall, object, room, face or corner, shows its action and its five arguments by number, its id or room effect, and every field the map file keeps for it, each changed by hand as one undo step. A field written empty is taken out, and a new one is added as name = value. **Hide raw fields** puts them away.

For picking many things at once and copying settings between them, see [Selecting and Shaping](Selecting-and-Shaping).
