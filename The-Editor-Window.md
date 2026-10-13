# The Editor Window

The editor has a top bar, the plan and 3D view in the middle, a side panel on the right, and a status bar at the bottom.

## The top bar

- **< Start** - back to the start screen. Your changes are already kept.
- The project name and the map name.
- **Floors**, **Ceilings**, **Heights**, **Lines** - how the plan is drawn. Floors and Ceilings show the textures. Heights colours every room by floor height, blue for low and red for high, so steps and pits stand out. Lines shows only the walls, in the colours of the game's automap.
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

Scroll to zoom at the pointer. Drag with the middle or right mouse button, or hold Space and drag with the left, to move around. The + and - keys zoom, and Home shows the whole map.

## 2D, Split and 3D

- **2D** - the plan alone.
- **Split** - plan and 3D view side by side. Drag the line between them. What you select in one is selected in the other.
- **3D** - the 3D view alone. Tab switches to it and back. See [The 3D View](The-3D-View).

## The side panel

Four tabs:

- **Inspector** - what you selected and its settings. With nothing selected it shows **Explain this map**, the map settings and any groups.
- **Textures** - the game's textures, to drag onto walls, floors and ceilings.
- **Objects** - monsters, items, decorations and prefabs. With **Show classic names** on, this tab is called Things.
- **Versions** - copies of the map WadSmith kept, each with a picture.

See [Things, Textures and Shelves](Things-Textures-and-Shelves) and [Projects and Files](Projects-and-Files).

## The status bar

- On the left, tips and what the pointer is over.
- **What is this?** - point at anything to read what it is (Shift+F1).
- **Guide** - the Guide's chapters.
- **Problems** - shows "No problems" or the count; click to open the list. See [Problems, Progression and Balance](Problems-Progression-and-Balance).
- At the far right, "All changes kept" or "Keeping your changes...".

Ctrl+K opens the command palette from anywhere.
