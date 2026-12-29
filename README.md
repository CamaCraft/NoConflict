# No Conflict

A client-side Forge mod for Minecraft 1.20.1 that lets several actions share one key. Hold the key and pick the action from a radial menu.

## Features

- Hold a shared key to open the menu. Point at an action and let go. A quick press now runs that action.
- Left-click an action in the menu to run it whenever you hold the key. To open the menu again, double-tap the key and keep it down.
- Right-click an action to choose it at once.
- Hold F3 for a menu of debug shortcuts, such as hitboxes and chunk borders.
- Your choices are saved. Your keybinds stay as they are in the Controls screen.
- Movement keys and the left and right mouse buttons are left alone.

## Installation

No Conflict needs Forge 47.4 or later and [Camafy](https://github.com/CamaCraft/Camafy) 0.1.0 or later. Put both jars in the client's `mods` folder. Servers don't need them.

## Commands

| Command | What it does |
| --- | --- |
| `/noconflict list keys` | Lists the ID of every keybind. |
| `/noconflict list categories` | Lists every keybind category. |
| `/noconflict find <category>` | Lists the keybinds of a category and their keys. |
| `/noconflict clear [key]` | Forgets your choice for one key, or for all of them. |

## Configuration

The settings are in `config/noconflict-client.toml`. Every option is explained in the file.

- `holdTime`: how long to hold a key before the menu opens, in milliseconds.
- `f3RadialMenu`: turns the F3 menu on or off.
- `ignoredKeybinds` and `ignoredCategories`: keybinds the mod leaves alone.
- `allowGuiOverlay`: lets the menu open over the inventory, but never over a chest.
- `defaultSelections`: choices a modpack makes for its players, such as `key.keyboard.1:tap:key.hotbar.1`.

## Known limits

- Some actions only work while the key is down. Left-click those in the menu.
- Some mods read the keyboard themselves and run next to your choice. Add their keybind to `ignoredKeybinds`.

## For developers

`net.camacraft.noconflict.api.NoConflictApi` tells client-side code how a keybind is reached.

You need Java 17 to build. Run `./gradlew publishToMavenLocal` in Camafy first, then `./gradlew build` here.

## License

GPL-3.0, see [LICENSE.txt](LICENSE.txt).
