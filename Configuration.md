File: `config/DimDoors.cfg`. Each world also has its own `DimensionalDoors/DimDoorsWorld.cfg` in its save folder (see the end). Options marked client only are read by the client alone.

## general

### Rifts

| Option | Default | Effect |
|---|---|---|
| `Enable Rift Griefing` | `true` | Growing rifts unravel blocks around them, step by step: stone to cobblestone to gravel to sand to nothing. |
| `Rift Growth Speed` | `1` | How fast open rifts grow while their chunk is loaded, until stabilized, closed or a door is placed on them. At 1, about 3 blocks around after an hour and 15 after a day. 0 stops growth. |
| `Max Rift Radius` | `0` | How far around them rifts can grow, in blocks. 0 for no limit. |
| `Enable Rift Spread` | `true` | Rifts near other rifts make more rifts. |
| `Enable Endermen Spawning from Rifts` | `true` | Groups of rifts, and single rifts grown for about an hour, spawn Endermen. |
| `World Thread Drop Chance` | `50` | Chance out of 1000 that a block a rift unravels drops [World Thread](Blocks-and-items#world-thread). |
| `Rebuild Doors At Rifts` | `false` | Coming back to a bare rift builds a matching door there, as the original did. Off: the rift stays a rift until a door is placed in it. |
| `Exit Search Radius` | `8` | How far around its column an exit looks for solid ground before building a [Fabric of Reality](Blocks-and-items#fabric-of-reality) platform under its door. |
| `Show Rift Cores` | `false` | Open rifts always show their spinning core. Off: only for a while after a [Rift Remover](Blocks-and-items#rift-remover) or [Rift Stabilizer](Blocks-and-items#rift-stabilizer) misses. Client only. |
| `Highlight Rift Cores For` | `15000` | How long cores show after a miss, in milliseconds. Client only. |
| `Rift Crack Size` | `1` | How big the black cracks of open rifts are drawn; 0 draws none. Client only. |
| `Rift Crack Shaking` | `1` | How much the cracks shake; 0 keeps them still. Client only. |
| `Rift Core Shaking` | `1` | How much the cores shake. Client only. |

### Portals

| Option | Default | Effect |
|---|---|---|
| `Enable Door Rendering` | `true` | Doors and trapdoors draw their portals. |
| `Portal Roundness` | `0.25` | From 0 (a rectangle) to 1 (an oval; a circle in a trapdoor). Client only. |
| `Portal Edge Roughness` | `1` | How fractal the edge is: 0 smooth, up to 3. Client only. |
| `Portal Spin Speed` | `1` | How fast the edge turns, as a multiple of a turn in about 8 seconds; 0 keeps it still. Client only. |
| `Open Portal Placement` | `forward` | Where an open door's portal goes: `vanilla` (set into the doorway, partly hidden by the panel), `narrow` (beside the panel) or `forward` (full width, just in front of the doorway). Trapdoors keep theirs beside the panel unless this is `vanilla`. Client only. |

### Limbo

| Option | Default | Effect |
|---|---|---|
| `Enable Limbo` | `true` | Dying in a pocket dimension sends players to Limbo. |
| `Enable Limbo Returns Inventory` | `true` | Players keep their items on the way into Limbo. |
| `Limbo Drops Inventory` | `true` | When items aren't kept: they fall where the player died, as in a normal death. Off: they are destroyed. |
| `Enable Hardcore Limbo` | `false` | Dying in Limbo respawns players there. |
| `Seamless Limbo Death` | `true` | With Hardcore Limbo: dying in Limbo wakes players up in its sky, without the death screen. |
| `Hunger in Limbo` | `false` | Players get hungry in Limbo. Off: food stays as it was on arrival. |
| `Universal Limbo In New Worlds` | `true` | What `Enable Universal Limbo` starts as in a new world. |
| `Limbo Entry Range` | `500` | How far players may be moved at random when sent to Limbo. |
| `Limbo Return Range` | `500` | How far players may be moved at random when they leave Limbo. |
| `Limbo Escape Destination` | `surface` | Where [Eternal Fabric](Blocks-and-items#eternal-fabric) sends players: `surface` (near where they were), `bed` (their bed, or world spawn) or `spawn`. |
| `Limbo Escape Unravels Landing` | `false` | A patch of [Unraveled Fabric](Blocks-and-items#unraveled-fabric) is left where they land. |
| `Dark Limbo` | `true` | Limbo is a starless midnight: unlit places are black and Eternal Fabric glows. Off: evenly bright, as in the original. |
| `Limbo Ambient Light` | `0` | With Dark Limbo and no shader pack: how far all light is lifted toward white, 0 to 1. Client only. |
| `Limbo Fog Density` | `0.1` | How thick Limbo's black fog is: at 0.1 all past 30 blocks is black, at 0.2 past 15. 0 for the old light fog. Client only. |
| `Limbo Shader Fog` | empty | Fog strength per shader pack, as `pack name=strength`. At 1 the sky turns black and the fog closes at about 20 blocks in Complementary, 15 in BSL; up to 2 is thicker, 0 is the pack's own Limbo. Unlisted packs get 1.6. A name can be the start of the pack's, with more after a `+`: `ComplementaryUnbound+EuphoriaPatches`. `/limbofog` sets it. Client only. |
| `Limbo Shader Light` | empty | Even light per shader pack, `pack name=light`, 0 to 1. Unlisted packs get 0.3. Client only. |
| `Monolith Spawning Chance` | `28` | Chance out of 100 that Monoliths spawn in a Limbo chunk. |
| `Enable Monolith Teleportation` | `true` | Monoliths can teleport players. |
| `Docile Monoliths in Limbo` | `true` | Monoliths in Limbo stare instead of attacking. |
| `Enable Fadeblooms` | `false` | [Fadeblooms](Blocks-and-items#fadebloom), faintly glowing flowers, grow in Limbo and light up around players carrying them. |
| `Fadebloom Light` | `1` | The light level of a planted Fadebloom. Eyes in the Shadows judges carried ones by it too, so keep it low. |
| `Fadebloom Held Light` | `14` | The light level around a player carrying one (Angelica's dynamic lights). |
| `Fadebloom Glow` | `8` | How brightly the petals are drawn in the dark, 0 to 15. Client only. |
| `Fadebloom Patches` | `2` | Patches of one to four Fadeblooms a new Limbo chunk tries to grow. |

### World generation

| Option | Default | Effect |
|---|---|---|
| `Cluster Generation Chance` | `2` | Chance out of 10000 that a chunk gets a cluster of rifts. |
| `Gateway Generation Chance` | `15` | Chance out of 10000 that a chunk gets a rift gateway. |
| `Fortress Gateway Generation Chance` | `33` | Chance out of 100 that a Nether fortress gets a rift gateway. |
| `EXPLOSIONS!!???!!!?!?!!` | `false` | Pocket walls are partly TNT. |
| `HOWMUCHTNT` | `25` | With that on, the weight against a wall block being TNT. |

## crafting

Each `Allow Crafting ...` option turns a recipe on or off (recipes in [[Blocks and items]]). On by default: Dimensional Door, Warp Door, Unstable Door, Transdimensional Trapdoor, Rift Remover, Rift Stabilizer, Limbo Materials (Liminal Lint, Enduring Fibers, Fabric of Finality), Rift Blade, Stable Fabric, Golden Door, Golden Dimensional Door, Rift Keys, Quartz Doors and Dungeon Doors (door variants of the `dungeon` and `nether_dungeon` kinds). Off by default, as they are loot: Rift Signature, Stabilized Rift Signature and Personal Dim Doors.

| Option | Default | Effect |
|---|---|---|
| `World Thread Requirement Level` | `4` | World Thread in the [Stable Fabric](Blocks-and-items#stable-fabric) recipe: levels 1 to 4 need 1, 2, 4 or 8. |

## loot

See [[Loot]].

| Option | Default | Effect |
|---|---|---|
| `Grave Chest Chance` | `17` | Percent of dungeon chests that are grave chests. |
| `OpenBlocks Graves` | `true` | With OpenBlocks, grave chests that are single plain chests on a solid block become OpenBlocks graves (see [[Loot]]). |
| `Loot Containers` | `minecraft:chest`, `minecraft:trapped_chest`, `etfuturum:barrel` | Containers filled with loot when a dungeon is built, by block name, if empty. |
| `Enable Rift Blade Loot` | `true` | [Rift Blades](Blocks-and-items#rift-blade) in grave chests. |
| `Enable Fabric of Reality Loot` | `true` | Fabric of Reality in dungeon chests. |
| `Enable World Thread Loot` | `true` | World Thread in dungeon chests. |
| `Rift Signature Loot Weight` | `20` | Weight in dungeon chests, against about 750 for the rest. 0 leaves it out. |
| `Stabilized Rift Signature Loot Weight` | `6` | The same. |
| `Personal Dimensional Door Loot Weight` | `10` | The same. |
| `Transcendent or Trepidation Book Loot Weight` | `9` | The same, for books of the [[Enchantments]]. |
| `Music Disc Loot Weight` | `9` | The same, split between the three discs. |

## door_variants

| Option | Default | Effect |
|---|---|---|
| `Door Variants` | vanilla, Et Futurum Requiem, Natura, Plant Mega Pack, Twilight Forest, Netherlicious, Erebus, Witchery, Biomic and other doors | Doors that get a dimensional variant, as `name=kind`. The name is the door's block or item, as F3+H shows it; an item with subtypes adds its damage, like `witchery:ingredient:152`. If the log says a door's block and item can't be matched up, name both as `block+item=kind`. Kinds: `pocket` (like the Dimensional Door), `warp` (like the Warp Door), `dungeon` (opens a new dungeon), `nether_dungeon` (a new dungeon from the Nether pack), `personal` and `golden`. A variant is crafted from door, Stable Fabric (an Ender Pearl for warp ones), door, when its kind's crafting option allows it. A plain door placed under a rift becomes its variant, except personal ones. Doors from missing mods are skipped, and doors that can't be found are logged. |
| `Trapdoor Variants` | wooden and iron trapdoors of the same mods | Trapdoors that get a [Transdimensional variant](Blocks-and-items#transdimensional-trapdoor), by block name. Each is crafted like the Transdimensional Trapdoor from its own trapdoor. An iron one only opens by redstone. |

## enchantments

[Transcendent](Enchantments#transcendent) (bows: arrows hit Endermen instead of them teleporting away) and [Trepidation](Enchantments#trepidation) (chestplates: a heartbeat when a hostile mob is within 5, 10 or 15 blocks) come only as books from dungeon chests.

| Option | Default | Effect |
|---|---|---|
| `Transcendent ID` | `170` | Enchantment ID; -1 leaves it out. |
| `Trepidation ID` | `171` | The same. |
| `Trepidation Mobs` | `*` | Mobs it senses, by entity name: `*` is every hostile mob, a name adds one, `-name` takes one out. |

## entity

| Option | Default | Effect |
|---|---|---|
| `Monolith Notice Range` | `8` | How close a player in sight must come for a Monolith to open its eye. |
| `Monolith Aggro Range` | `35` | How far a Monolith with its eye open keeps watching a player. Its sounds reach about as far. |
| `Monolith Aggro Screen Effect` | `1` | How strongly the screen pulses red and glitches while a Monolith is about to take you, 0 to 1. Client only. |
| `Door Render Entity ID`, `Monolith Entity ID`, `Falling Dripstone Entity ID` | `89`, `125`, `126` | Entity IDs. |

## dimension, provider, biome

| Option | Default |
|---|---|
| `Limbo Dimension ID` | `-23` |
| `Public Pocket Dimension ID` (all pockets) | `-24` |
| `Dungeon Pocket Dimension ID` | `-25` |
| `Personal Pocket Dimension ID` | `-26` |
| `Pocket Provider ID`, `Limbo Provider ID`, `Personal Pocket Provider ID` | `124`, `113`, `125` |
| `Limbo Biome ID`, `Pocket Biome ID` | `148`, `147` |

## DimDoorsWorld.cfg

Per world, in `<save>/DimensionalDoors/`.

| Option | Default | Effect |
|---|---|---|
| `Enable Limbo Escape` | `true` | Walking on the Eternal Fabric at the bottom of Limbo takes players out. |
| `Enable Universal Limbo` | `Universal Limbo In New Worlds` | Dying in any dimension, not just a pocket, sends players to Limbo. |
| `Enable Rift Cluster Blacklist` | `true` | The rift cluster list below is a blacklist; `false` uses the whitelist. |
| `Rift Cluster Blacklist` / `Whitelist` | empty | Dimensions as ranges, like `-100, -10 - -1, 20 - 30`. |
| `Enable Rift Gateway Blacklist` | `true` | The same for rift gateways. |
| `Rift Gateway Blacklist` / `Whitelist` | empty | The same. |
