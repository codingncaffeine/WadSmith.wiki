# Make Me a Map

**Make me a map**, the orange tile on the start screen when a game is chosen, builds a whole map for that game while you watch: rooms and corridors, doors, locked doors with their keys, stairs, lifts, secrets, teleporters, monsters for every difficulty, bosses, weapons, ammunition and health. It opens as an ordinary map you can change like any other: every door, lift and secret in it is the same object the editor's own tools make.

## What every map has

WadSmith measured 316 maps from ten of the most acclaimed community map sets and made sure every made map has what they have in common, whatever its seed, size and style:

- **Ways round.** Rooms join up in loops, so the map folds back on itself instead of running off in a line, and a door from a later part of the map leads back into an earlier one: it opens only from the far side, a shortcut once you get there.
- **Windows.** A nook off one room ends in a window into the next, so you see where you are going before you get there.
- **Height.** Balconies along the walls of big rooms, with stairs up to them and monsters on them shooting down; drops from a higher room back into a lower one; columns to fight round.
- **Traps.** Stepping up to a key on its dais opens monster closets around you; more closets open as you walk into rooms, and many monsters wait silently.
- **Hazards that mean something.** Nukage, lava and water run as channels along walls, as rivers across a hall with a bridge where you cross, or flood a hall round dry walkways, sometimes with an island holding armour or a medikit; never a stray square in the middle of a floor.
- **Light from somewhere.** Your game's own lamps and torches stand in brighter patches of floor under a light panel; torches flicker like fire, hurting floors glow, the odd lamp blinks.
- **Power-ups where they help.** A berserk early on, a backpack about halfway, a megasphere in a secret, a radiation suit by the nukage, invulnerability before a boss fight; ammunition and health tighter than before, the Challenge slider setting how tight.
- **Rooms of every size and shape.** Great halls and small chambers, some halls with bevelled corners, walls that change look every few rooms, trim on balconies, columns and window frames.

## The page

The left side holds your choices; the right side draws the map from above as you choose, with what it holds and what the editor's checks say about it underneath. Nothing is made until you press **Make it**.

### Use things from

A row for each of your games that WadSmith found: your base game first, then one game of each other kind (Doom II, Heretic, Hexen, Strife), and Duke Nukem 3D and Quake when you have them, which lend their textures (their enemies come later). Each row has up to four boxes:

- **Textures** - rooms may look like that game's: its walls, floors and ceilings.
- **Monsters** - its monsters may be in the map.
- **Weapons** - its weapons join the base game's along the way, each in its own slot, with its ammunition. The base game's weapons are always there.
- **Music** - the map may play one of its tracks, picked by the seed. The track chosen is named under the rows.

Another game's things are copied into the map's folder when the map uses them; the map still plays in your base game. A monster whose pictures share a name with your base game's cannot come yet, and its row names it. For a Doom map, a row offers Doom II's monsters when you have Doom II.

### Size, style and sky

- **Maps** - one map, or an episode of 3, 5 or 8 maps in a row, each harder than the last, with the bosses in the last (and one halfway through an episode of five or more). The last map of an episode ends the game.
- **Size** - Small, Medium, Large or Huge: 8 to 40 rooms.
- **Style** - **Base**: tech-base rooms, some halls with bevelled corners. **Caves**: rough rooms with their corners cut, low and lit by torches. **Castle**: big tall halls with rows of pillars and torches. **Mixed**: each part of the map, between locked doors, in a style of its own.
- **Open to the sky** - None, Some or Lots of the rooms have the sky for a ceiling.

### Challenge

One slider from Gentle to Brutal, named in your game's own difficulty names. It sets how many monsters there are, how tough, and how much ammunition and health there is to spare. Every map holds monsters for every difficulty, so it plays at whichever you pick in the game.

### Locked doors and bosses

- **Locked doors** - none to three, each with its key earlier on the way, on a dais in a room of its own. Strife opens its doors with quest items instead, so a Strife map has none.
- **Bosses** - none to three, waiting in an arena before the exit.

### With

- **Secrets** - small hidden rooms off the way, each behind a door that looks like the wall beside it, with something worth finding.
- **Stairs** and **Lifts** - rooms at different heights, joined by stairs or a lift.
- **Teleporters** - a pad at a dead end that sends you back to where that part of the map begins.
- **Dark places** - some rooms dim, a light glowing or flickering in them.
- **Ambushes** - in some rooms the monsters wait silently until they see you.
- **Traps** - monster closets beside a room whose doors open behind you as you walk in, or round you as you step up to a key.
- **Water and lava** - channels along walls, rivers with a bridge, and flooded halls with walkways: water, and your game's own hurting floors, such as nukage and lava.
- **Decorations** - your game's lamps and torches lighting the rooms, columns and barrels in the corners, trees under the sky.

### Seed

Two words the map is made from, and named after. The same words and choices make the same map on any computer, so you can share them and a friend gets your map. **Shuffle** picks two new words; **Surprise me** picks every choice at random.

## Making it

- **Make it** - makes the map as a project of its own, named after the seed, and opens it in the editor.
- **Make it and play** - the same, then plays it in GZDoom straight away.

Made maps go in the **Made maps** folder inside WadSmith's projects folder, or the folder chosen under **Maps made for you** in [Preferences](Preferences) (also **Change...** at the foot of the page). They are listed under **Your maps** for their game with your other maps. A made map plays in GZDoom, even when **Plays in** is set to a classic port.

The page remembers your last choices, with a new seed each time. With a made map open, **Make another like it** in the command palette (Ctrl+K) opens the page with that map's choices. An episode opens on its first map; the map's name in the top bar becomes a button that lists the others.

## From the command line

`wadsmith-cli generate` makes the same maps without the window; see [Command Line](Command-Line).
