# No Conflict

A client-side mod for Forge 1.20.1 that ends keybind conflicts: bind as many actions as you like to one key, and when several share it, holding the key opens a radial menu of them. Flick the mouse to the action you want and let go. Pick an action as the key's **tap** (a quick press runs it; holding still opens the menu) or as its **hold** (holding the key holds that action; a double-tap-and-hold opens the menu). A radial menu on `F3` holds every debug combination, so `F3 + A` needs no finger stretching.

Nothing is unbound: every action keeps the key you gave it, every mod and every keybind screen (vanilla's, Controlling's) shows and edits the real bindings. A press is *routed* to the chosen action instead, and the other actions on that key answer "not yours" to it.

**Requires:** Minecraft 1.20.1, Forge 47.4+, Camafy 0.1.0+. Client side only: a server needs nothing.

## Install

The jar in the client's `mods`, Camafy beside it. The config is `config/noconflict-client.toml`; your selections are saved to `config/noconflict-selections.json`.

## Features

### The radial menu
Hold a key with several actions and the menu opens with all of them; release on one to run it and make it the key's tap selection. Right-click an entry to select it without releasing; click an entry to make it the key's hold selection. Pages when the menu is crowded (`paginationEnabled`, `itemsPerPage`; the mouse wheel turns them). `triggerOnSelection` runs the action as the menu closes. Colours, radius, text scale, animation speed, background darkness and a click sound are config keys (below).

### How a press is routed
- **A tap** is known when you let go: the press is then replayed through the game's own keyboard or mouse handler with the key routed to the tap selection, and released at the end of the tick, so every way a mod listens (its keybind's clicks and held state, a raw key listener asking `matches`, Forge's input events) sees one ordinary press.
- **A hold** is routed to the hold selection once the key has been down for `holdTime`, or at once when one action is both tap and hold, and lets go with the key.
- **Inside a screen** the press goes to the tap selection at once.
- `Esc`, `F1`, `F3` and `F4`, which the game acts on by key code, get their selection directly instead of a replay.

### What is left alone
Keybinds in `ignoredCategories` (movement by default), the keys in `abandonedKeys` (the mouse buttons) and the keybinds in `ignoredKeybinds` (attack, use) never open a menu. A keybind sharing a key with an ignored one stays bound so both run together as in vanilla (`ignoredConflictBehavior = KEEP_BOUND`; `UNBIND` silences it instead); either way it is logged at start.

## Configuration

`config/noconflict-client.toml`, by section (each key has a comment in the file):

| Section | Keys |
| --- | --- |
| `General` | `f3RadialMenu` (true), `holdTime` (200 ms), `doubleTapTime` (300 ms), `triggerOnSelection` (true), `defaultTapBehavior` (`DO_NOTHING` or `TRIGGER_ALL` for a conflicted key with no selection) |
| `Filters & Defaults` | `ignoredCategories` (`["key.categories.movement"]`), `abandonedKeys` (`["key.mouse.left", "key.mouse.right"]`), `ignoredKeybinds` (`["key.attack", "key.use"]`), `ignoredConflictBehavior` (`KEEP_BOUND`), `defaultSelections` (`trigger_key:mode:keybind`, e.g. `key.keyboard.1:tap:key.hotbar.1`; the saved selections win over it) |
| `Radial Menu` | `radius` (80), `paginationEnabled` (true), `itemsPerPage` (8), `allowGuiOverlay` (false: the menu over other screens), `guiOverlayBlacklist` |
| `Radial Menu Visuals` | `backgroundOpacity` (0.5), `textScale` (1.0), `animationSpeed` (7.0); the colours as ARGB hex without `#` (`separatorColor` `44FFFFFF`): `separatorColor`, `regularItemColor`, `hoveredItemColor`, `selectedItemColor`, `selectedHoveredItemColor`, `holdIndicatorColor` |
| `Radial Menu Audio` | `toggleSound` (true), `toggleVolume` (0.5) |

## Commands

All client-side:

| Command | What it does |
| --- | --- |
| `/noconflict list keys` · `/noconflict list categories` | Every keybind id, or every category. |
| `/noconflict find <category>` | The keybinds of a category with their keys. |
| `/noconflict clear [key]` | Forget every saved tap and hold selection, or one key's (`key.keyboard.b`). |

## API

`net.camacraft.noconflict.api.NoConflictApi`: `isManaged(KeyMapping)`, `getPhysicalKey(KeyMapping)`, `getTapSelection(Key)`, `getHoldSelection(Key)`, for HUD and keybind mods (Binders shows a routed keybind's real key and how it is reached). Camafy's key display asks No Conflict first.

## Known limitations

- A mod that polls `isDown()` in a tick handler sees a tap as one tick of the key down; make such an action the key's **hold** selection and it mirrors the physical key.
- A mod that reads raw GLFW state or compares key codes itself (instead of asking its keybind with `matches`) bypasses the routing and runs beside your selection: add its keybind to `ignoredKeybinds`.
- Hotkeys used inside inventories reach the menu only with `allowGuiOverlay`; server-backed container screens (chests) never allow the overlay, which would desync the container.
- The `F4` entry on the F3 menu switches game mode through `/gamemode`, so it needs operator permission on a server.
- Controllable overwrites `KeyMapping.isActiveAndMatches` itself, so with it the dispatch is filtered at Forge's events only (a warning in the log).

## Building

`./gradlew build` (Java 17, Forge 1.20.1) with Camafy published to mavenLocal first; the jar lands in `build/libs`. The version history is `changelog.txt`; `AUDIT.md` holds the code audit.

## Licence

GPL-3.0 (`LICENSE.txt`, credits in `CREDITS.txt`).
