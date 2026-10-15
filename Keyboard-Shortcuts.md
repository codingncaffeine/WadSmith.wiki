# Keyboard Shortcuts

Every command with a shortcut is listed here, taken from the command palette (Ctrl+K), which also lists commands that have no key. There are two key presets. **WadSmith keys** are the default. **Doom Builder keys** are switched on with **Doom Builder keys** in [Preferences](Preferences). An empty cell means that preset gives the command no key. Keys that are the same in both presets appear in both columns.

## Tools

| Command | WadSmith keys | Doom Builder keys |
| --- | --- | --- |
| Select tool | `V` |  |
| Select corners only |  | `V` |
| Select walls only |  | `L` |
| Select rooms only |  | `S` |
| Select objects only |  | `T` |
| Room tool | `R` | `Ctrl+D` |
| Door tool | `D` | `Shift+D` |
| Window tool | `W` |  |
| Teleport tool | `T` |  |
| Light tool | `L` |  |
| Stairs tool | `S` |  |
| Measure tool | `M` |  |

## Edit

| Command | WadSmith keys | Doom Builder keys |
| --- | --- | --- |
| Undo | `Ctrl+Z` | `Ctrl+Z` |
| Redo | `Ctrl+Y` or `Ctrl+Shift+Z` | `Ctrl+Y` or `Ctrl+Shift+Z` |
| Copy | `Ctrl+C` | `Ctrl+C` |
| Cut | `Ctrl+X` | `Ctrl+X` |
| Paste | `Ctrl+V` | `Ctrl+V` |
| Duplicate | `Ctrl+D` |  |
| Delete | `Delete` | `Delete` |
| Join the selected rooms | `J` | `J` |
| Turn the selection left | `Ctrl+[` | `Ctrl+[` |
| Turn the selection right | `Ctrl+]` | `Ctrl+]` |
| Mirror the selection left–right | `Shift+H` | `Shift+H` |
| Mirror the selection top–bottom | `Shift+V` | `Shift+V` |
| Select nothing | `Esc` | `C` |
| Select everything | `Ctrl+A` | `Ctrl+A` |
| Invert the selection | `Ctrl+I` | `Ctrl+I` |
| Bring back the last selection | `Ctrl+L` | `Ctrl+L` |
| Copy properties | `Ctrl+Shift+C` | `Ctrl+Shift+C` |
| Paste properties | `Ctrl+Shift+V` | `Ctrl+Shift+V` |

## View

| Command | WadSmith keys | Doom Builder keys |
| --- | --- | --- |
| Show the 3D view alone | `Tab` | `W` |
| Show the player's size | `G` |  |
| Show the whole map | `Home` | `Home` |
| The game's view | `G in 3D` | `G in 3D` |
| Put the 3D camera here | `'` | `'` |
| Show the selection | `Shift+Home` | `Shift+Home` |
| Go to a point… | `Ctrl+G` |  |
| Finer grid | `[` | `[` |
| Coarser grid | `]` | `]` |
| Command palette | `Ctrl+K` or `Ctrl+Shift+P` | `Ctrl+K` or `Ctrl+Shift+P` |
| What is this? | `Shift+F1` | `Shift+F1` |

## Panels

| Command | WadSmith keys | Doom Builder keys |
| --- | --- | --- |
| Problems |  | `F4` |
| Find and replace | `Ctrl+F` | `Ctrl+F` |

## Play

| Command | WadSmith keys | Doom Builder keys |
| --- | --- | --- |
| Play | `F9` | `F9` |
| Play from here | `Shift+F9` | `Ctrl+F9` |

## WadSmith

| Command | WadSmith keys | Doom Builder keys |
| --- | --- | --- |
| Preferences | `Ctrl+,` | `F5` |

## Your own keys

In the command palette (Ctrl+K), pick a command and press `Alt+Enter`, then the key you want: it becomes the command's key on the plan, in its tooltips and in the palette. A command that had that key loses it, and the palette says so. `Esc` keeps the old key and `Backspace` leaves none. Preferences puts the preset's keys back.

## Other keys and mouse actions

These are not commands in the palette.

### On the plan

| Action | How |
| --- | --- |
| Zoom | Scroll at the pointer, or `+` and `-` |
| Move around | Drag with the middle or right button, or hold `Space` and drag with the left; the arrow keys scroll when nothing is selected (with Doom Builder keys, always) |
| Move the selection | The arrow keys move it a grid step, `Shift` one unit; with Doom Builder keys, `Ctrl` and an arrow. A run of presses is one undo step |
| Add to or remove from the selection | `Shift` and click |
| Select inside a box | With Select, drag over empty space: `Shift` adds, `Ctrl` takes away, `Ctrl+Shift` keeps only what is in both |
| Round room | Hold `Ctrl` while dragging with Room; `[` and `]` change the sides |
| Room corner by corner | Click corners; click the first again to close, `Enter` to finish, `Backspace` takes back a corner |
| Keep a side to 15 degrees | Hold `Shift` while placing a corner |
| Place an object exactly | Hold `Shift` as you drop it (otherwise it lands on the grid) |
| Turn or resize a selection by its handles | `Shift` goes freely, `Ctrl` resizes from the middle, `Esc` puts it back |
| Measure freely | Hold `Shift` while dragging with Measure |
| Stop | `Esc` stops drawing or a move; with another tool, it returns to Select; otherwise it selects nothing |

### In the 3D view

| Action | How |
| --- | --- |
| Orbit | Drag to turn, right-drag to move, scroll to come closer |
| Fly | Drag to look; `W` `A` `S` `D` to move, `Q` down, `E` up; `Shift` for speed |
| Walk | Drag to look; `W` `A` `S` `D` to move; `Shift` to run |
| Fly and Walk with Doom Builder keys | `E` `S` `D` `F` to move; in Fly, `Page Up` and `Page Down` go up and down |
| Arrow keys | Also move the camera |
| Show the whole map | `Home` |
| Game's view | `G` |
| Move a floor or ceiling | `Ctrl` and scroll over it (8 at a time, `Shift` for 1); `Ctrl` and drag follows the pointer |
| Slide a wall's texture | `Ctrl` and drag it; `Ctrl` and an arrow key nudges it by 8 (`Shift` for 1) |
| Line up the textures along a wall | `Ctrl+A` over a face |
| Pick up a surface's picture | `Ctrl+C` over a wall, floor or ceiling |
| Put the picture on a surface | `Ctrl+V` over a wall, floor or ceiling (with nothing under the pointer, these copy and paste the selection) |

### Elsewhere

| Action | How |
| --- | --- |
| Command palette | Arrow keys choose, `Enter` does it, `Esc` closes |
| Close Preferences | `Esc` |
