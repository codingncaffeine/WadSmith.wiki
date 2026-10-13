# Projects and Files

## What a project plays in

The start screen has **Plays in** beside **Start a map**, and Map settings (click outside the map so nothing is selected) has the same row:

- **GZDoom** - everything WadSmith can make; the map is kept in GZDoom's own format (UDMF). The default.
- **Vanilla Doom (Chocolate Doom)** - the 1993 engine's format and limits, as Chocolate Doom and the DOS game play it.
- **Limit-removing (Crispy Doom)** - the same format without the engine's limits, as Crispy Doom plays it.

With a classic target the project keeps its map in the classic format, written back from the editor through GZDoom's own table of what each classic line type means; the editor is the same either way. Problems lists anything on the map that has no classic type (an action only GZDoom has), so nothing is dropped in silence. GZDoom plays the classic file as it is; the node builder the classic ports need, their limits as checks and playing in the port itself are still to come.

## What a project is

Each map you make lives in a project: a plain folder. GZDoom can play the folder as it is; nothing in it is in a format only WadSmith reads. WadSmith writes every file to a temporary file first and then swaps it in, so a crash never leaves a half-written map.

A project folder holds:

| What | Where |
| --- | --- |
| The project's record | `wadsmith.json` - the project's name, its game, when it was made, and for each map its name, music, sky, next map and where it came from (new, remix or import) |
| Your maps | `maps/SLOT.wad`, one file per map, in GZDoom's own map format |
| Map settings | `zmapinfo.txt`, written when a map's name, music, sky or next map differs from the game's |
| Borrowed textures | `textures/` and `flats/` - pictures copied in from your other games |
| Prefabs | a folder of saved rooms and things |
| Versions | `.wadsmith/versions/SLOT/` |

New projects go in a `WadSmith` folder inside your Documents folder: "My map", "My map 2" and so on for new maps, and "GAME SLOT remix" for remixes. A remix is your own copy; the game's files are never changed.

## Opening a project

- **Open a project...** on the start screen, then pick the folder.
- Pick one from **RECENT**.
- Start WadSmith with the folder: `wadsmith PROJECT_FOLDER`.

A folder without `wadsmith.json` is not a project. A project saved by a newer WadSmith asks you to update.

## Nothing needs saving

Every change is kept as you make it. The status bar says "All changes kept", or "Keeping your changes..." for a moment.

## Versions

WadSmith keeps copies of the map, each with a small picture and a note on why:

- when the map opens,
- each time you press **Keep a version**,
- each time you press **Play**,
- the map as it was before you go back to an older copy.

Open the **Versions** tab to see them. **Go back to this version** makes a copy the map again, and keeps the map as it is now as a version first, so you can come back to it. If the newest version already holds the map as it is, nothing new is kept.

## Where WadSmith keeps its own files

WadSmith follows the usual Linux folders:

| What | Where |
| --- | --- |
| Settings | `~/.config/wadsmith/settings.json` |
| Data, including the asset library (your games extracted to plain files) in `assets` and Freedoom in `games/freedoom` | `~/.local/share/wadsmith` |
| Log files | `~/.local/state/wadsmith/logs/wadsmith.log` |
| Cache | `~/.cache/wadsmith` |
| Projects | `Documents/WadSmith` |

If you have set `XDG_CONFIG_HOME`, `XDG_DATA_HOME`, `XDG_STATE_HOME` or `XDG_CACHE_HOME`, those are used instead. The Documents folder is the one your desktop names. Older logs are kept beside the current one, numbered.

## Portable mode

`wadsmith --portable DIR` keeps settings, logs and the asset library in `DIR`, in the folders `config`, `data`, `state`, `cache` and `projects`, instead of the usual places.

## Command-line options

- `wadsmith --version` prints the version and licence, then exits.
- `wadsmith --help` shows the options.

See [Command Line](Command-Line) for the `wadsmith-cli` tool.
