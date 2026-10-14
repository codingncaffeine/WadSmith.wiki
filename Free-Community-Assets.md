# Free Community Assets

The shelves' chooser (the drop-down above the pictures on the **Textures** and **Objects** tabs) lists free sources after your own games. Nothing is downloaded until you pick one.

## Realm667 (Objects shelf)

Pick **Realm667 (free)** to browse the community's repository: over a thousand monsters, weapons, items, props and effects, in Doom, Heretic/Hexen and Strife styles, each with its own picture. The group drop-down beside the chooser narrows it to Monsters, Weapons, Decorations and so on, and the search box finds one by name or author.

- Point at one to read who made it and what it is.
- Drag one onto the plan or onto a floor in the 3D view. WadSmith downloads it (usually a few KB), copies it into your project and places it. The corner of a tile says **Get** until it has been downloaded.
- Everything the object needs comes with it: its definition, pictures and sounds. If it was made to replace one of the game's own monsters, it is brought in as an object of its own instead, so your other monsters stay as they are. If one of its picture names is already used by your game, it is renamed.
- When an object brings several (a monster and its ghostly twin), the others wait on the Objects shelf under your game.
- Objects drawn in another game's colours (a Heretic-style monster in a Doom map) keep their own colours.
- Downloaded objects play in GZDoom only; a project set to play in a classic port says so.

## Texture packs (Textures shelf)

Pick **Texture packs (free)** for the Doom Wiki's list of texture packs (fetched from the idgames archive) and Realm667's texture stock.

- Point at a pack to read what it is and what its author allows.
- Click a pack to download it. It then has its own place on the chooser, under its name, and shows its textures. Textures that are the same as your game's own are left out.
- Drag a texture onto a wall, a floor or a ceiling. It is copied into your project; if your game already has a texture of that name, the copy gets a new name.
- Type a name in the search box and click **Find** to look for more packs on idgames.

## Freedoom and Blasphemer

While WadSmith has not found them, **Freedoom (free)** and **Blasphemer (free)** are on the chooser. Click **Get** to download one (checked against its published checksum). It then counts as one of your games: its textures and objects show on the shelves for any map.

## Credits

Every download keeps its credits: who made it, where it came from and what its author allows, in the project's `credits` folder, one file each. They travel with an exported `.pk3`. Some community assets reuse art from other games; their credits say so, so read them before you share a map.

## The sources

These are the work of the people and sites that share them:

- [Realm667](https://www.realm667.com) - the community's repository of monsters, weapons, items, props and textures, each by its own authors.
- [The idgames archive](https://www.doomworld.com/idgames/), reached through [Doomworld](https://www.doomworld.com)'s public API and downloaded from its mirrors at [Michigan Tech's Linux Users Group](https://mirrors.lug.mtu.edu/idgames/), [youfailit.net](https://youfailit.net/pub/idgames/) and [infania.net](https://ftpmirror1.infania.net/pub/idgames/) - the home of the texture packs.
- [The Doom Wiki](https://doomwiki.org) - its list of the community's texture packs, each by its own authors.
- [Freedoom](https://freedoom.github.io) and [Blasphemer](https://github.com/Blasphemer/blasphemer) - free games under the BSD licence.

## Where downloads are kept

Lists are kept for a week, pictures and downloads for good, in WadSmith's data folder under `library`. A download is made once and used by every project. With the internet off, WadSmith shows what it already has.
