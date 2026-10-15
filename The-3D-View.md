# The 3D View

The 3D view is a picture of your map matched to GZDoom's own. Use the **2D / Split / 3D** buttons, or press Tab to switch to it alone and back.

## Orbit, Fly and Walk

The three buttons at the top left of the 3D view choose how the camera moves. The view opens in **Fly**, standing at the player start's eyes and facing its way, as the game starts the map; Play From Here (Shift+F9) starts the player where the camera stands.

| Mode | What it does | Keys |
| --- | --- | --- |
| **Orbit** | Turn around the map like a model on a table. | Drag to turn, right-drag to move, scroll to come closer. |
| **Fly** (the default) | Move freely through the map, through walls and floors. | Drag to look, WASD to move, Q down, E up, Shift for speed. |
| **Walk** | Walk as the player does: eye height, up steps, stopped by walls. | Drag to look, WASD to move, Shift to run. |

Home turns to Orbit and shows the whole map. With the Doom Builder key preset, movement is on E S D F instead of WASD (see [Keyboard Shortcuts](Keyboard-Shortcuts)).

## Tools in the 3D view

The tool column on the left of the map area works in the 3D view as on the plan. The status line says what the chosen tool would do where the pointer is.

- **Room:** drag on a floor to draw a room (Shift makes it square, Ctrl round). Drag away from a solid wall to pull a new room out of it, sharing the wall.
- **Door** and **Window:** click near the opening between two rooms. Drag along it to choose the width.
- **Stairs:** drag across a floor from the bottom to the top.
- **Switch:** click the door or lift it works, then the solid wall where it goes.
- **Teleport:** click the room to step on, then where the player arrives.
- **Light:** click a spot. **Measure:** drag across a floor.

## Handles

With **Select**, a click picks the wall face, floor, ceiling or thing under the pointer; **Shift+click** adds more or takes one back. A texture let go on one of the picked walls or floors goes on all of them and nothing else, and **Delete** deletes what is picked. A click on any part of a door picks the door, with its settings in the Inspector.

What you have selected shows small squares in the 3D view. Drag a room's corners or a wall's ends across the floor, a wall face's middle square to slide the wall sideways, or a window's top and bottom squares to move its head and sill. Hold Shift to move freely instead of on the grid. Each drag is one undo step.

## Editing in 3D

- **Drop** a texture on a wall, floor or ceiling, and an object on a floor.
- **Heights:** hold Ctrl and scroll over a floor or a ceiling to move it 8 at a time (Shift: 1). Ctrl and drag moves it with the pointer.
- **Alignment:** hold Ctrl and drag a wall's texture to slide it. Ctrl with an arrow key nudges it by 8 (Shift: 1). Ctrl+A on a face lines up the textures of the walls along it, as if they were one wall.

What you select in the plan is selected in the 3D view, and the other way round, in Split.

## Game's view

The **Game's view** button (or G in the 3D view) shows GZDoom's own picture from where the 3D view stands. It is drawn on a private screen, so no window opens on your desktop. It takes a few seconds; move the camera for another picture, and turn the button off to go back. It needs GZDoom.

## Play from here

Shift+F9 plays the map starting where the 3D view stands, if the player fits there. See [Playing Your Map](Playing-Your-Map).
