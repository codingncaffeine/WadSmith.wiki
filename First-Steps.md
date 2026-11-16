# First Steps

This page walks through the start screen and then through making and playing a first map.

## The start screen

The first time you open WadSmith it asks one question: **Have you made Doom maps before?**

- **No, I'm new** - WadSmith teaches as you go: tips in the status bar, the Guide, and full tooltips in plain words.
- **Yes, I have** - tips and the Guide's invitations are off, tooltips are short, and classic names (sector, linedef, thing) are used. Everything else stays.

The answer only sets how much WadSmith teaches. The editor is the same either way, and Preferences, under Teaching, changes any of it later.

Under **YOUR GAMES** on the left is a list of the games WadSmith found, each with a small picture and how many of your maps are for it. Click one to choose it; the start screen opens on that game again next time.

The chosen game is shown on the right with its picture. Under **Start a map** are four tiles:

- **Make me a map** (orange) - WadSmith builds a whole map for that game from your choices. See [Make Me a Map](Make-Me-A-Map). It is greyed out, with "Not for ... yet", on a game it cannot make maps for.
- **New map** - one lit room and a player start, ready to play.
- **Remix a map** - a list of that game's own maps. Pick one to start from it. Your game files are never changed; your changes become a project of your own.
- **Guided first map** - a new map with seven short steps beside it, about ten minutes. It shows when "Invite me to the Guide" is on in Preferences.

**Plays in**, beside the heading, sets what a map started there plays in (see [Projects and Files](Projects-and-Files)).

Below the tiles is **Your maps**: the maps you made for that game, newest first, each with **Open**, **Rename**, **Copy** and **Delete**. Delete moves the map into a Deleted folder inside your maps folder; move it out again to bring it back. Maps for a game WadSmith did not find right now are behind **Maps for other games** at the foot of the list of games.

**Maps** follows: every map WadSmith has for that game, as cards with a picture. The first card is the game's own maps; then each official add-on found (Deathkings under Hexen); then each collection of map packs found in your folders (a WAD, or a ZIP with every WAD in it). A WAD you keep both as its ZIP and taken out of it is one card, the loose file's. A pack made for another pack (a fix for one of its maps, which shows that pack's textures) says **Loaded over** that pack on its card when the two lie in one folder or one ZIP: playing it, or opening one of its maps, loads that pack first. A card's picture is the pack's own title screen, or its first map drawn as the automap shows it. Click a card to see its maps, and click a map to edit it; **‹ Back** returns to the cards. The search box finds a set by its name or a map in it, and inside a set shortens its maps. WadSmith watches the folders you added: a WAD you copy, move or unzip into one is listed a moment later, no restart needed. The pack is never changed; your changes become a project of your own, and the pack is loaded with it in the editor and when you play, so its own textures and things are there.

**Playing a game as it is:** right-click a game in the list of games and choose **Play**, or right-click a card (the game's own, an add-on or a single pack) and choose **Play**. It starts in UZDoom or GZDoom from the title screen, with the engine's own settings and saves, as if you had started it yourself.

The bar at the top has **Add WADs** (**Pick a game file...** to point WadSmith at DOOM2.WAD or a ZIP holding it, **Add a folder...** to tell it where your games and map packs are; it looks in the folders beside and above it too, and inside ZIPs) **Open a project...** (open a WadSmith project folder; a folder of map files instead offers their maps) and **Open a map file...** (open a WAD, PK3 or ZIP from anywhere, a friend's for instance: one map opens at once, several are offered under the bar; the file is never changed). When something cannot be opened, a strip under the bar says why and what to do. With no game found, the right side offers these and a **Get Freedoom** button instead.

The **Preferences** button at the top right opens [Preferences](Preferences) (Ctrl+,).

## Your first played map

The Guided first map takes you through these steps. You can do the same on any new map.

1. **Pick a game** in the list and choose **Guided first map** (or **New map**).
2. **Draw a room.** Pick **Room** at the top left of the plan and drag a rectangle against the room you have. Drawn against it, the two rooms share a wall.
3. **See it in 3D.** Press Tab to fill the window with the 3D view and drag to turn around. Press Tab again to come back.
4. **Put a door between them.** Pick **Door** and click the wall the two rooms share.
5. **Give a wall a new look.** Open **Textures** on the right and drag a picture onto one of your walls, on the plan or in the 3D view.
6. **Add a monster and a weapon.** Open **Objects** on the right and drag a monster and a weapon onto the floor of a room.
7. **Add a way out.** Click a wall where you want the way out, then press **Make it the exit switch** in the Inspector. The switch is one picture wide (64), so WadSmith cuts a piece that size out of the wall where you clicked and the rest stays wall. Using the switch in the game ends the map.
8. **Play it.** Press F9, or **Play** at the top. WadSmith checks the map first and offers to fix anything that would spoil it.

Nothing needs saving: every change is kept as you go, and **Undo** (Ctrl+Z) takes back the last one.

## Where next

- [The Editor Window](The-Editor-Window) names every part of the screen.
- [Building Rooms](Building-Rooms) and [Smart Objects](Smart-Objects) go further.
- [Learning Tools](Learning-Tools) lists the Guide's other chapters.
