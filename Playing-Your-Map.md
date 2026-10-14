# Playing Your Map

Press F9, or the **Play** button at the top, to play the map in UZDoom (or GZDoom), or in a classic port chosen under the arrow's **Play in**. This needs UZDoom or GZDoom installed; see [Installing](Installing), and [Preferences](Preferences) under **Engine** to choose which.

## Difficulty

The arrow beside **Play** lists the five difficulties in the game's own words. The one with a tick is used from then on. For Doom they run from "I'm too young to die" to "Nightmare!"; Heretic, Hexen and Strife have their own names. Objects appear or not according to their difficulty flags; see [Things, Textures and Shelves](Things-Textures-and-Shelves).

## What happens when you press Play

1. WadSmith keeps your latest changes and checks the map.
2. If something would break the game, a card appears: "Before you play: ... would break the game", with the sentences that say what. It has three buttons:
   - **Fix them and play** - makes the fixes WadSmith knows, each one a separate undo step, then plays.
   - **Play anyway** - plays without fixing.
   - **Cancel** - goes back to the editor.
3. WadSmith keeps a version of the map, labelled "Played", then starts the game on your map and the chosen difficulty.
4. While the game runs, **Play** is greyed out and WadSmith keeps your changes.
5. When you close the game, WadSmith says "Back from the game." and anything the game complained about comes back to **Problems**. If the game could not find a texture, the problem names it and where it is used.

The first time a map comes back from the game without an error, a small card says what you made. **Carry on** closes it; **Celebrate your firsts** in [Preferences](Preferences) turns it off.

The pre-flight check stops only for errors. Warnings are in the Problems list but do not stop Play. See [Problems, Progression and Balance](Problems-Progression-and-Balance).

## Play in a classic port

**Play in**, in the arrow's menu, chooses the engine (UZDoom or GZDoom, named as found) or a classic port installed for the map's game (Chocolate, Crispy, dsda-doom, Woof, Nugget Doom). A port plays the map exported for it; see [Exporting and Classic Ports](Exporting-and-Classic-Ports).

## Play from here

Shift+F9, or **Play from here (where the 3D view stands)** in the arrow's menu, starts the game where the 3D view stands. Turn on 3D first. If that spot is outside the map, or the player does not fit there, WadSmith says so and does not play.

## Versions kept on each Play

Every Play keeps a copy of the map in **Versions**, so the map you played is always there to come back to. See [Projects and Files](Projects-and-Files).

## Map settings

Click outside the map so nothing is selected. The Inspector shows **MAP SETTINGS**:

| Setting | What it does |
| --- | --- |
| **Name** | What players see as the map's name, on the automap and between maps. Empty means the game's own name for this map. |
| **Music** | The music for this map: the game's own, or any of the game's tracks. |
| **Sky** | The sky over the map: the game's own, or any sky the game has. |
| **After the exit** | Where the exit leads: the game's next map, another map of your project, or "The game ends". |
| **Hub** | GZDoom: the hub the map is in. The maps of one hub keep their state while the player goes between them (doors opened, monsters killed, items picked up), and the player keeps their keys until leaving it, as in Hexen. Choose the game's own, no hub, another of the game's hubs, or a hub of your project's own; each choice names its maps. |

A Hexen map keeps the rest of its settings from Hexen's own list: its number, its hub, its skies and its lightning. These are written to `zmapinfo.txt` in your project, which GZDoom reads with the map. If your project holds a `zmapinfo.txt` that WadSmith did not write, WadSmith leaves it alone and says so here.

On a remixed map, a "Plays like the original" line lists the behaviour switches GZDoom turns on for the original map. The remix asks for the same ones, so it plays the same.

## If Play does nothing

If no engine is found, WadSmith tells you where to get UZDoom for your system. Editing still works. See [Troubleshooting](Troubleshooting).
