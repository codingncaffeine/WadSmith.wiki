# Smart Objects

Doors, lifts, stairs, windows, switches, secrets, teleporters, exits, lights, platforms and water are made with a click and stay editable. WadSmith also recognises them in maps made elsewhere. Click one and the Inspector names it and shows its settings. Tool keys here are the WadSmith keys; see [Keyboard Shortcuts](Keyboard-Shortcuts).

## Doors

Pick **Door** (D) and click the dashed line where two rooms meet. A door is built into that opening, in a doorway as tall as the door's picture (a short frame either side with the wall above it), and with wall either side of the door when the opening is wider than a door; drag along the opening for a door of the width you want. It opens when the player uses it, with the game's door and track textures. For a classic doorway, draw a short corridor between the rooms first and click its end.

Inspector settings:

- **Opens** - **Upward** (its ceiling rises, as Doom's doors do), **Slides aside** or **Swings** (as Hexen's doors do; see [Sliding and swinging doors](#sliding-and-swinging-doors)), and in Strife **Like Strife's doors** (the game's sliding door pictures, which slide open). Ctrl+K has **Make the door slide aside**, **Make the door swing** and **Make the door open upward** for the selected door.
- **Speed** - Normal or Fast.
- **After opening** - Closes again, or Stays open.
- **Locked with** - the key the player needs, from the game's own keys: Doom's cards and skulls (the card or the skull of that colour both work), Heretic's three keys, Hexen's eleven keys, and Strife's keys and passes.
- **Monsters open it too**, **Starts open**.
- **Looks like** - a strip of the game's own door pictures, in every game; right-clicking the door on the plan offers the same. The doorway takes the picture's height: the wall shows above a short door, and a tall one fills the doorway.
- **Locking it** - drag a key from the Objects shelf onto the door, right-click the door and pick **Lock with the red key**, or choose under **Locked with**. The key itself then goes somewhere the player reaches first (**Place the red key...** under the door's settings puts it where you click next).
- **Opens to** and **Opened from** - what the door does, shown for information.

When the map has no key of that colour yet, **Place the ... key** puts one where the player reaches it first; otherwise **Select its key** finds it.

**Remote doors:** press **Add a switch that opens it**, then click a solid wall. Part of it becomes a switch, and the door gets a tag.

**Clicking a door:** any part of it - the door, the short frame either side, its sides, or its face in the 3D view - selects the door, and the Inspector shows its settings (with what you clicked below them).

**Deleting a door:** select it and press **Delete** (or **Delete this door** at the bottom of the Inspector). The door and its frames go, and the wall it stood in closes up like the wall beside it, with the same textures on each side. To put a different door there, pick **Door** and click that wall: the new door goes through it, from one room to the other. A switch that opened the deleted door does nothing afterwards.

**Pieces of wall:** the wall either side of a door is a piece of wall closed from floor to ceiling. Deleting one of its faces opens that piece up: it joins the room beside it, which keeps its floor and ceiling.

## Sliding and swinging doors

In a GZDoom project any door can slide aside or swing open instead of rising: select it and choose under **Opens**. WadSmith builds it the way Hexen does, as a polyobject: the door's walls are kept in a small pen below the map and carried into the doorway when the map starts. The plan draws the door in gold where it stands, and the 3D view shows it there.

- **Two halves that part** - a double door: two halves that slide apart into the walls either side, or swing open together.
- **Slides toward** - which end of the doorway it slides into, by the compass. There must be wall there as wide as the door.
- **Swings into** - which side of the doorway it swings into. GZDoom draws a swinging door as tall as the room it swings into, so its doorway is that room's height.
- **Speed**, **After opening**, **Looks like**, **Locked with**, **Monsters open it too** and **Add a switch that opens it** work as for any door.

Turning, mirroring, copying or deleting the room keeps the door whole. The classic ports have no polyobjects, so a classic project offers only doors that rise. Hexen's own polyobjects, the ones its scripts move, show where they stand too and say what they are when you point at them; Problems names a polyobject the game cannot place.

## Switches

A switch's Inspector has **Select what it works on** (dashed lines join it to its targets), **Works again and again**, and **Not a switch**. Click it on the plan or in the 3D view, or click the alcove it sits in. **Delete** takes the switch away and gives back the wall it was set into: the alcove closes up, and the wall is one wall again with the texture of the wall beside it. Exit switches go the same way.

## Lifts

Click a room whose floor is higher than the room beside it and press **Make it a lift**. Using its wall from below brings it down. Settings: **Speed**, **Waits down for** (seconds), **Monsters set it off too**, and information on where it goes down to and what sets it off. **Add a switch that lowers it** works like the door's switch.

## Stairs

Pick **Stairs** (S) and drag from the bottom of a staircase to the top. WadSmith cuts steps the player can climb. Settings: **Select all the steps**, **Steps**, **Each step rises**, **Even the steps out**.

## Windows

Pick **Window** (W) and drag along a wall, or click it. Settings: **Sill height** (more than 24 above a floor, the player cannot climb in), **Top height**, and **Nothing walks or flies through**. Any part of a window, its wall or its face in the 3D view, selects the window. **Delete** takes it away and the wall it was in closes up like the wall beside it.

## Secrets

Draw a small room off another, click it and press **Make it a secret**. Finding it counts toward the secrets at the end of the map. Settings: **Hidden on the in-game map**, **Make its door look like the wall**, **Not a secret**.

## Keys

Drag a key from the **Objects** shelf (group **Keys**) into a room the player reaches without going through its door. Click a key and press **Select the doors it opens** to check.

## Teleporters

Pick **Teleport** (T), click the room to step on, then the spot the player arrives at. Or select a room and press **Make it a teleport pad**. Settings: **Select where it goes**, **Monsters are sent too**, **Works again and again**, **Not a teleporter**. The arrival spot has **Select the walls that send here**.

## Exits

Click a solid wall where the switch should go and press **Make it the exit switch**: the switch picture is set into the wall where you clicked, as wide and as tall as the picture, in an alcove with the wall above it when the room is taller; the rest stays wall. On a wall between two areas the button is **End the map when walked across**. An exit's **Goes to** chooses The next map or The secret map. **Not an exit** removes it.

## Lights

Pick **Light** (L) and click in a room. Settings: **Colour**, **Exact colour**, **Reach**, **Shines** (Steady, Pulsing, Flickering, Flickering at random), **Second reach**, **Height above floor**, **Soft edge**.

## Platforms and water

Select a room. **Add a floating platform** adds a slab across the whole room that the player walks under and stands on; the room must be tall enough. **Fill it with water** adds see-through water the player swims in, its surface 32 above the floor. Settings: **It is** (Solid, Water, Passable), **Bottom**, **Top**, **See-through**, and textures for the top, underside and sides. **Remove the platform** or **Drain the water** takes it away. The game reads a platform from a little control room outside the map; **Select its control room** shows it.
