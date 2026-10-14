# Problems, Progression and Balance

WadSmith checks your map as you work and tells you in plain sentences what would break or spoil it.

## The Problems panel

The **Problems** button in the status bar shows "No problems" or the count. Click it to open the list. Each row has a mark (errors stand out), a sentence, and often two buttons:

- **Show** - selects it and brings it into view on the map.
- A fix button - fixes it as one step you can undo.

## What is checked

**Errors** (these stop the pre-flight check before Play):

- There is no player start. The fix is **Add one**.
- A wall or floor uses a picture the game does not have, so the game shows a checkerboard.
- A monster or player start stands partly inside a wall and cannot move. The fix is **Nudge them out**.
- The exit cannot be reached from the player start.
- A key cannot be reached from the player start, because every way to it goes through a locked door the player cannot open first.
- A key door can never open, because the map has no key of that colour.
- After a Play: the game had no texture of a given name and drew a checkerboard.
- A polyobject's spot or anchor names a polyobject the game cannot place. The fix is **Take it out**.

**Warnings:**

- There is more than one player start.
- There is no way to finish the map yet.
- A room is not closed: a gap in its walls lets the game draw it wrongly.
- A wall has a part with no texture on it. The fix is **Use the room's texture**.
- A wall has rooms on both sides but is not marked as open. The fix is **Mark them open**.
- A thing stands outside every room.
- A teleporter sends nowhere, because no arrival spot matches it.
- A door opens too low for the player (56 tall).
- A way through is too narrow for the player (32 across, more on a slant), or an opening between rooms is too low. The fix for low openings is **Raise the ceilings**. The plan marks them in red.
- A wall's action works on a tag no area has.
- A door's side wall slides up with the door. The fix is **Anchor them**.
- Objects are on no difficulty, so they never appear. The fix is **Put them on every difficulty**.
- A switch shows none of the game's switch pictures, so nothing changes on the wall when the player uses it. A door's or lift's own edge is not counted as a switch.
- For a map that plays in vanilla Doom, there are fewer than four deathmatch starts.
- For a map that plays in vanilla Doom, see-through middle pictures are made of overlapping patches, which vanilla Doom smears (the Medusa effect). The fix is **Take the middle pictures off**.
- Solid walls show more of their picture than it has, or see-through parts of it (tutti-frutti).
- For a map that plays in vanilla Doom, a player can see more floors and ceilings, pieces of wall, objects or openings at once than vanilla Doom draws, from the rooms named: the game stops with "no more visplanes" there, or walls and objects go missing. Fewer different heights, lights and floor pictures in sight fixes the first.

The key checks use each game's own keys. In Hexen, and in any map in a hub, a door whose key is on another map of the hub is no problem.

## From start to exit

WadSmith walks the map from the player start to see what a player must do to finish it. Open it with **Explain this map** in the Inspector with nothing selected, or from the command palette. The card has sections, each line with a **Show** button:

- **WHAT IT IS MADE OF** - how many doors, lifts, stairs, windows, secrets, switches, teleporters and exits.
- **KEYS** - which doors each key opens, and doors whose key is missing.
- **FROM START TO EXIT** - numbered steps, such as "Pick up the red key", "Open the red door", "Reach the exit: the map can be finished", or why the exit cannot be reached.
- **WHAT THE PLAYER MEETS** - monsters, weapons, ammunition, health, armour and power-ups on Easy, Normal and Hard.
- **WHERE IT STARTS**.

The card follows your changes while it is open. **Close** closes it.

## The Balance meter

Under **WHAT THE PLAYER MEETS**, each difficulty gets a sentence and a bar. It sets the monsters' total health against the damage the ammunition you placed can do, counting the 50 bullets the player starts with. It also counts the health to pick up. The middle of the bar is exactly enough; the right end is twice that.

The sentences run from "plenty of ammunition" and "just enough ammunition, with little to waste" to "the player runs out of ammunition long before the monsters run out".

The meter leaves out infighting, the berserk fist and blast damage on crowds, so it errs on the safe side. For now it knows only the Doom family's weapons; for other games it says so and gives no reading.
