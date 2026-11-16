When a dungeon is built, its empty chests are filled. About one in six (`Grave Chest Chance`) becomes a grave chest: the remains of someone who died there. Chests that already hold something in the schematic are left alone.

## Loot categories

The loot comes from Forge loot categories, which [TooMuchLoot](https://github.com/GTNewHorizons/TooMuchLoot) and MineTweaker can change:

| Category | Chests |
|---|---|
| `dimensionalDungeonChest` | Dungeon chests. |
| `dimensionalGraveChest` | Grave chests. |

Either can be set for one dungeon pack or one dungeon by adding a category named after it:

| Category | Used for |
|---|---|
| `dimensionalDungeonChest.ruins` | Dungeon chests in the Ruins pack. |
| `dimensionalDungeonChest.ruins.DeadEnd_6x-LavaTrap_Open_100` | Dungeon chests in that dungeon only. |
| `dimensionalGraveChest.nether` | Grave chests in the Nether pack. |

The pack name is in lower case (`ruins`, `nether`, or a custom pack's folder name). The dungeon name is its schematic's name, as `/dd-list` shows it (see [[Dungeons]]).

A chest uses the most specific category that exists: the dungeon's, else the pack's, else the base one. One that exists is used even if it holds nothing, so an empty category leaves those chests empty.

## Special items

Two items stand for something made as the chest is filled, marked with the NBT tag `DimDoorsLoot`:

| Item | NBT | Becomes |
|---|---|---|
| `minecraft:book` | `{DimDoorsLoot:"enchantedBook"}` | A [Transcendent](Enchantments#transcendent) or [Trepidation](Enchantments#trepidation) book, at a random level. |
| `minecraft:skull`, damage 3 | `{DimDoorsLoot:"graveHead"}` | The head of a player who died in a pocket dimension, or of a Dimensional Doors author. |

A plain `minecraft:enchanted_book` entry gives a random enchantment of any kind, as everywhere in Forge.

## Grave chests

Every damageable item drawn into a grave chest comes worn (30 to 90% damage), and half the time with one enchantment it could have, at level 1. Transcendent and Trepidation are never among them.

With OpenBlocks installed, a grave chest that is a single plain chest standing on a solid block becomes an OpenBlocks grave holding the same loot (`OpenBlocks Graves`). Trapped chests, double chests and other containers stay chests. The grave faces the way the chest did and bears the name of a player who died in a pocket dimension, or of a Dimensional Doors author. Right-click it to read how they died. Dig it with a shovel to spill its loot on the ground.

Unlike players' own graves, these never spawn skeletons or bats, never call up a storm when dug, and equip nobody.

## Defaults

`dimensionalDungeonChest`, 6 draws:

| Item | Weight | Count |
|---|---|---|
| Iron Ingot | 160 | 1-3 |
| Coal | 120 | 1-3 |
| Nether Quartz | 120 | 1-3 |
| Book | 100 | 1 |
| Gold Ingot | 80 | 1-3 |
| [World Thread](Blocks-and-items#world-thread) | 80 | 2-12 |
| Diamond | 40 | 1-2 |
| Emerald | 20 | 1-2 |
| [Fabric of Reality](Blocks-and-items#fabric-of-reality) | 20 | 16-64 |
| [Rift Signature](Blocks-and-items#rift-signature) | 20 | 1 |
| Golden Apple | 10 | 1 |
| [Personal Dimensional Door](Blocks-and-items#personal-dimensional-door) | 10 | 1 |
| [Transcendent](Enchantments#transcendent) or [Trepidation](Enchantments#trepidation) book | 9 | 1 |
| [Stabilized Rift Signature](Blocks-and-items#stabilized-rift-signature) | 6 | 1 |
| [Music discs](Blocks-and-items#music-discs) (three) | 3 each | 1 |

`dimensionalGraveChest`, 7 to 10 draws:

| Item | Weight | Count |
|---|---|---|
| Bone | 250 | 1-2 |
| Rotten Flesh | 200 | 1-2 |
| Name Tag | 40 | 1 |
| Glass Bottle | 35 | 1 |
| Iron Pickaxe, Bow | 30 each | 1 |
| Arrow | 30 | 8-32 |
| Ender Pearl, Ghast Tear | 30 each | 1 |
| Iron helmet, chestplate, leggings, boots | 25 each | 1 |
| Iron Sword | 20 | 1 |
| Stone Sword, [Rift Blade](Blocks-and-items#rift-blade) | 10 each | 1 |
| Chainmail helmet, chestplate, leggings, boots | 10 each | 1 |
| Music Disc 11 | 5 | 1 |
| Player head | 5 | 1 |

The options in the `loot` section of the [[Configuration]] change these defaults; a loot tool changes the categories after them.

## With TooMuchLoot

`/loot generate dimensionalDungeonChest` writes the category to `config/TooMuchLoot/loot/generated/`. Copy it to `config/TooMuchLoot/loot/`, rename the category and change it. For example, Lava Trap chests holding only cake and the special book:

```xml
<?xml version="1.0" encoding="UTF-8" standalone="yes"?>
<LootGroup category="dimensionalDungeonChest.ruins.DeadEnd_6x-LavaTrap_Open_100" loading_mode="OVERRIDE" count_min="3" count_max="3">
    <loot item="minecraft:cake" damage="0" weight="1" count_min="1" count_max="1"/>
    <loot item="minecraft:book" damage="0" nbt="{DimDoorsLoot:&quot;enchantedBook&quot;}" weight="1" count_min="1" count_max="1"/>
</LootGroup>
```

`/loot reload` applies changed files.
