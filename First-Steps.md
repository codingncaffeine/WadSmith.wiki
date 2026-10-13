# First Steps

This page walks through the start screen and then through making and playing a first map.

## The start screen

The first time you open WadSmith it asks one question: **Have you made Doom maps before?**

- **No, I'm new** - WadSmith teaches as you go: tips in the status bar, the Guide, and full tooltips in plain words.
- **Yes, I have** - tips and the Guide's invitations are off, tooltips are short, and classic names (sector, linedef, thing) are used. Everything else stays.

The answer only sets how much WadSmith teaches. The editor is the same either way, and Preferences, under Teaching, changes any of it later.

Under **YOUR GAMES** there is one tile for each game WadSmith found. Each tile has:

- **Remix a map** - a list of that game's own maps. Pick one to start from it. Your game files are never changed; your changes become a project of your own.
- **New map** - one lit room and a player start, ready to play.
- **Guided first map - 10 minutes** - a new map with seven short steps beside it. It shows when "Invite me to the Guide" is on in Preferences.

Below the tiles are **Pick a game file...** (point WadSmith at DOOM2.WAD or a ZIP holding it), **Add a folder...** (tell WadSmith where your games are; it looks in the folders beside and above it too, and inside ZIPs) and **Open a project...** (open a WadSmith project folder). Projects you opened before are listed under **RECENT**; point at one to see its folder. With no game found there is a **Get Freedoom** button instead.

Each game's tile also has **Your maps**: the maps you made for that game, newest first, each with **Open**, **Rename**, **Copy** and **Delete**. Delete moves the map into a Deleted folder inside your maps folder; move it out again to bring it back. Maps for a game WadSmith did not find right now are listed under the tiles, under **Your other maps**.

A tile also has **Maps found near your games** when WadSmith found map packs for that game in your folders (WADs with maps that are not a base game, loose or inside ZIPs): pick one of their maps to edit it. The pack is never changed; your changes become a project of your own, and the pack is loaded with it in the editor and when you play, so its own textures and things are there.

The **Preferences** button at the top right opens [Preferences](Preferences) (Ctrl+,).

## Your first played map

The Guided first map takes you through these steps. You can do the same on any new map.

1. **Pick a game tile** and choose **Guided first map** (or **New map**).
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
