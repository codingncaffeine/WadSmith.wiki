# Preferences

Open Preferences with the **Preferences** button on the start screen or in the editor's top bar, with Ctrl+, (F5 with the Doom Builder keys), or from the command palette. Every change is saved at once. **Done**, or Esc, closes it.

## Display

- **Larger text and controls** - makes everything a quarter bigger. It is easier to read on a small or far-away screen, such as a handheld or a TV.
- **Show each game's cover picture** - the start screen fetches each game's cover from its Wikipedia article, once, and keeps it in WadSmith's cache; until it arrives, and when the article has none, the game's own title screen is shown. Off, nothing is fetched.
- **Use the desktop's own title bar** - your desktop draws the window's title bar and buttons instead of WadSmith. It takes effect the next time WadSmith starts.

## Teaching

These are set by the question on the start screen, and you can change them here at any time.

- **Show tips in the status bar** - a short tip at the bottom of the editor about the next thing worth trying. Each one stops once you have done what it teaches.
- **Show the tips again** - starts the tips again from the first one.
- **Invite me to the Guide** - controls the **Guided first map** tile on the start screen. The **Guide** button and Ctrl+K open every chapter either way.
- **Tooltips** - how much a tooltip says: **Full**, **Brief: the first sentence**, or **Off**. Nothing else changes.
- **Celebrate your firsts** - a small card the first time your map comes back from the game. Nothing else changes when it is off.
- **Play an object's sound when pointing at it on the shelf** - pointing at a monster on the Objects shelf plays the sound it makes when it sees you; an item plays its pickup sound. It is quiet, and only the last one pointed at plays. This needs SDL2; see [Installing](Installing).

## If you have mapped before

- **Show classic names** - labels use the names of the classic editors: sector, linedef, sidedef, vertex, thing, light level, lower unpegged. Every tooltip still gives WadSmith's own name.
- **Doom Builder keys** - the Doom Builder key preset: W for the 3D view, E S D F to move in it, V L S T to pick only corners, walls, rooms or objects, Ctrl+D to draw, Shift+D for a door, C to select nothing, Ctrl+F9 to play from here. Every command and its key is in the command palette (Ctrl+K), and the whole list is in [Keyboard Shortcuts](Keyboard-Shortcuts).

## Game folders

WadSmith looks in the usual places for your games by itself, where GZDoom's own settings search, and inside ZIP files. Pick a game file or add a folder here when your games are somewhere else; the folders beside and above the one you choose are looked in too.

- **Pick a game file...** - point WadSmith at DOOM2.WAD, HERETIC.WAD or a ZIP holding one; its folder is added.
- **Add a folder...** - tell WadSmith about a folder that holds your games.
- **Remove** beside a folder - WadSmith stops looking in it. The games in it are not touched.

## Engine

The game Play and the game's view start your map in. WadSmith looks for UZDoom first, then GZDoom, wherever their packages put them, and the list shows each one found and where it is.

- **The one found first** - follows what is installed: UZDoom when it is there, else GZDoom.
- An engine in the list - Play always starts that one. The Objects shelf reads that engine's own data for the next map you open.
- **Choose...** - point WadSmith at an engine it did not find: the `uzdoom` or `gzdoom` program (`uzdoom.exe` on Windows), an AppImage of either, or a Flatpak's command. An AppImage not yet marked as a program is marked for you.

If the engine you chose is moved or removed, Preferences says so, and Play starts the one found first until you choose another.

## Maps made for you

Where [Make Me a Map](Make-Me-A-Map) puts the maps it makes: the **Made maps** folder inside WadSmith's projects folder until you choose another. Each map is a folder of its own, listed under **Your maps** for its game with your other maps.

- **Change...** - pick the folder made maps go to. Maps already made stay where they are, and stay listed.
- **Use the default** - put them in the Made maps folder again.

## About

Shows the version, a short description, the licence (GNU General Public License, version 3 or later) and a **Project page** button that opens WadSmith's page on GitHub in your browser. Your game files are only ever read.
