All but `/limbofog` need operator rights.

| Command | Does |
|---|---|
| `/dd-rift <name>` | Opens a rift at your head to the dungeon whose name contains `<name>`; the shortest such name wins. |
| `/dd-rift <age>` | Opens a rift a few blocks in front of you, grown as if it had been loaded that long, to a random dungeon. Ages read like `90s`, `15m` or `1h30m`; a bare number is minutes. |
| `/dd-random [name]` | Opens a rift to a random dungeon, or to a random one of those whose names contain `[name]`. |
| `/dd-list [page]` | Lists the dungeons by name, ten to a page. |
| `/dd-create` | Places a door to an empty pocket, facing north, for building a dungeon (see [[Dungeons]]). |
| `/dd-export <type> <name> <open\|closed> [weight]` | Saves the dungeon you are in as `Type_Name_Open_Weight.schematic` in `config/DimDoors_Custom_schematics/`. |
| `/dd-export <schematic name> override` | The same, under any name. |
| `/dd-deleterifts [dimension]` | Removes every rift and its link in a dimension, yours if left out. |
| `/dd-resetdungeons` | Clears every dungeon at the next server start, except those with players in them, freeing their space. |
| `/dd-tp <player> <dimension>` | Moves a player into a dimension. |
| `/dd-tp <player> <x> <y> <z>` | Moves a player in their dimension. |
| `/dd-tp <player> <dimension> <x> <y> <z>` | Both. |
| `/limbofog` | Client only, in Limbo: sliders for its fog, applied as you move them. Without a shader pack it sets `Limbo Fog Density`; with one, that pack's `Limbo Shader Fog` and `Limbo Shader Light` (see [[Configuration]]). |
