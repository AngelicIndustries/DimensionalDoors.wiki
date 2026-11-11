Dungeons are rooms built from schematics. Going through a dungeon's iron doors builds the next room, so they chain into a run.

## Packs

| Pack | Name in [[Loot]] categories | Used by |
|---|---|---|
| Ruins | `ruins` | Chains started anywhere but the Nether. The original's rooms and 6.x's. |
| Nether | `nether` | Chains started in the Nether, and doors of the `nether_dungeon` kind. |

A chain stays in its pack, unless the pack's `rules.txt` lets it change (`AllowPackChangeOut`, `AllowPackChangeIn`). Rooms that need Et Futurum Requiem's blocks are left out without it.

## Names

A dungeon is named after its schematic: `Type_Name_Open_Weight`, for example `DeadEnd_6x-LavaTrap_Open_100`. `/dd-list` lists them, `/dd-rift <name>` opens a rift to one, and [[Loot]] categories use them. Schematics named any other way are never picked.

| Part | Meaning |
|---|---|
| Type | Where in a chain it may come, one of the pack's types (see below). |
| `Open` or `Closed` | Closed dungeons get Monoliths around them, which stop players breaking out, and their biome's mobs. |
| Weight | How often it comes up against others of its type, 0 to 10000. 100 if left out. |

The Ruins types:

| Type | For |
|---|---|
| `Hub` | Rooms with four or more Dimensional Doors. |
| `SimpleHall` | Halls between rooms: one or two Dimensional Doors, no traps. Usually closed. |
| `ComplexHall` | Rooms with up to three Dimensional Doors, puzzles or locks, and maybe an exit. |
| `Trap` | A trap to get past, never one that kills outright, usually with one door on. |
| `Maze` | Mazes with up to three Dimensional Doors. |
| `Exit` | Rooms leading back out through an exit, without Dimensional Doors. |
| `DeadEnd` | Rooms with no door but the entrance, usually holding treasure. |

## Building a dungeon

1. Build in a pocket. `/dd-create` places a door to an empty one.
2. Use vanilla blocks, Et Futurum Requiem blocks, and these: [Fabric of Reality](Blocks-and-items#fabric-of-reality), [Eternal Fabric](Blocks-and-items#eternal-fabric), [Unraveled Fabric](Blocks-and-items#unraveled-fabric), [Solid Static](Blocks-and-items#solid-static), and the [Warp](Blocks-and-items#warp-door), [Dimensional](Blocks-and-items#dimensional-door), [Personal Dimensional](Blocks-and-items#personal-dimensional-door) and [Transient](Blocks-and-items#transient-door) Doors. Other blocks become Fabric of Reality; rifts and entities are not saved.
3. Mark it up:

   | Block | Becomes |
   |---|---|
   | [Warp Door](Blocks-and-items#warp-door) | The entrance, where players arrive. Every dungeon needs one. |
   | Warp Door on sandstone | An exit back to where the chain started. The sandstone becomes the block under it. |
   | [Dimensional Door](Blocks-and-items#dimensional-door) | A door to the next room, built when someone goes through. |
   | End portal frame | A Monolith. |
   | Empty chest or trapped chest | Filled with [[Loot]]. Chests holding something keep it, so empty them before exporting again. |

   Other doors stay ordinary doors.
4. Stand inside and run `/dd-export <type> <name> <open|closed> [weight]`. It saves the smallest box holding every block within 50 blocks of you, so clear away anything else, to `config/DimDoors_Custom_schematics/`. `/dd-export <name> override` takes any name, for types of other packs.

## Custom packs

Schematics directly in `config/DimDoors_Custom_schematics/` join the Ruins pack. A folder there is a pack of its own, named after the folder, holding its schematics and a `rules.txt`:

```
Version 1
Types:
Hall
Vault

Settings:
AllowPackChangeOut = true

Rules:
Vault -> Hall
? ? ? -> Hall#3 Vault#1
? -> Hall
```

- `Types:` lists the types its schematic names may start with.
- `Settings:`
  - `AllowDuplicatesInChain`: the same room may come twice in a chain. Default `true`.
  - `AllowPackChangeOut`: chains may move from this pack to another. Default `true`.
  - `AllowPackChangeIn`: chains from other packs may move into this one. Default `true`.
  - `DistortDoorCoordinates`: where a room's exits come out in the world drifts from the entrance, farther the deeper the chain. Default `false`.
  - `PackWeight`: how likely a chain moving to another pack picks this one, 1 to 10000. Default `100`.
  - `DuplicateSearchLevels`: read, 0 to 5, but has no effect.
- `Rules:` pick the next room's type. Rules are tried in order, and the first whose types match the end of the chain so far wins, with `?` matching any type. It gives the types to pick from, each with an optional `#weight`.
- Lines starting with `##` are comments.

The Ruins and Nether `rules.txt` files are in the mod jar under `schematics/`.
