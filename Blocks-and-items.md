Recipes can be turned off one by one in the `crafting` section of the [[Configuration]]. Loot weights are out of about 750 for dungeon chests (see [[Loot]]).

## Blocks

### Fabric of Reality

The walls of pockets, three kinds by metadata:

| Kind | What |
|---|---|
| Fabric of Reality | The inner walls of pockets, and the platform built under exit doors. |
| Ancient Fabric | Unbreakable. Found only in dungeon rooms. |
| Altered Fabric | The inner walls of personal pockets. |

Glows (light 15) and rifts never eat it. Drops nothing, except itself with Silk Touch. Right-click Fabric of Reality or Altered Fabric with a full block to turn it into that block; sneak to place normally.

Get it: dungeon chests (weight 20, 16 to 64), or Silk Touch.

### Eternal Fabric

Unbreakable and never decays. The outer shell of every pocket, and the dark red pools at the bottom of Limbo. Walking on it in Limbo takes you out (`Limbo Escape Destination`). Hums nearby.

Can't be obtained.

### Unraveled Fabric

Limbo's ground. In Limbo it slowly decays the blocks around it, step by step: other blocks to [Solid Static](#solid-static), to cobblestone, to gravel, to Unraveled Fabric. Doors, rifts, Eternal Fabric, Fadeblooms and blocks with tile entities never decay.

Drops [Frayed Filament](#limbo-materials) 10% of the time (more with Fortune, always with Fortune III), else itself.

### Solid Static

Static made solid, the first step of Limbo's decay. Needs an iron pickaxe; hisses nearby. Found in 6.x dungeon rooms too.

Drops [Infrangible Fiber](#limbo-materials), more with Fortune; itself with Silk Touch.

### Fadebloom

A pale flower that grows in Limbo and glows faintly in the dark. Carried, it lights up around you, with Angelica's dynamic lights. Plants on Unraveled Fabric, grass or dirt, and never decays.

Off by default: `Enable Fadeblooms` turns it on, and `Fadebloom Light`, `Fadebloom Held Light`, `Fadebloom Glow` and `Fadebloom Patches` set it up.

Get it: pick it in Limbo.

### Rift

A tear leading somewhere, drawn as a black crack. Can't be touched or mined, and grows back a few seconds after a block is put in its place.

- **Growth:** an open rift grows while its chunk is loaded and eats the blocks around it step by step: stone to cobblestone, to gravel, to sand, to nothing. Fabric, doors, obsidian and blocks of iron, gold, lapis, diamond and emerald are safe. A [Rift Stabilizer](#rift-stabilizer) stops it for good.
- **Endermen:** grown rifts, and rifts with others close by, spawn Endermen now and then.
- **Spread:** rifts with two others close by can make one more.
- **World Thread:** blocks a rift eats drop [World Thread](#world-thread) 5% of the time.
- **Closing:** a [Rift Remover](#rift-remover) closes it: it swells, then snaps shut with its sound.
- **Doors:** a door set on a rift takes over where it leads.

Rifts come from rift clusters in the world, used gateways, [Rift Signatures](#rift-signature) and broken doors. The `general` section of the [[Configuration]] sets how they grow, spread and look.

## Doors

Walk into an open dimensional door, facing it, to go through. Placed on a [rift](#rift), a door leads where the rift did. A plain iron, wooden or golden door placed under a rift becomes its dimensional version. A new pocket is a 39-block cube walled in [Fabric of Reality](#fabric-of-reality), with the same kind of door inside.

### Dimensional Door

Leads into a new pocket of its own. Recipe: Iron Door, [Stable Fabric](#stable-fabric), Iron Door in a row.

### Warp Door

Inside a pocket, leads out to the place in the world the pocket stands for, building a door and platform there. Elsewhere, a plain door. Recipe: Oak Door, Ender Pearl, Oak Door in a row.

### Unstable Door

Leads somewhere random each time, with no way back. Drops an Iron Door. Recipe: Dimensional Door, Eye of Ender, Dimensional Door in a row.

### Personal Dimensional Door

Leads to your own personal pocket, walled in Altered Fabric. The door inside takes you back to the one you last came through. Players only.

Get it: dungeon chests (weight 10). Recipe, off by default: Quartz Door, [Stable Fabric](#stable-fabric), Quartz Door in a row.

### Golden Dimensional Door

A Dimensional Door whose pocket stays loaded, through the golden door inside it. Recipe: Golden Door, [Stable Fabric](#stable-fabric), Golden Door in a row.

### Golden Door

A plain door that opens only by redstone, like an iron door. Recipe: 6 gold ingots, as a door.

### Quartz Door

A plain door. Recipe: 6 nether quartz, as a door.

### Transient Door

A one-use door in gateways: walk through it and it becomes a rift. Can't be obtained; the [Rift Blade](#rift-blade) makes them.

### Door variants

Dimensional versions of other mods' doors, named after their kind: Dimensional, Warp, Dungeon (a new dungeon), Infernal (a new Nether dungeon), Personal or Anchored (a Golden Dimensional Door). Recipe: the door, a catalyst, the door in a row; the catalyst is an Ender Pearl for Warp ones, [Stable Fabric](#stable-fabric) for the rest. `Door Variants` lists which doors get one.

### Transdimensional Trapdoor

Inside a pocket, an open one drops you into the world below the place the pocket stands for. Elsewhere, a plain trapdoor. Drops a plain trapdoor. Recipe: Trapdoor, Ender Pearl, Trapdoor in a column.

Other mods' trapdoors get Transdimensional versions too (`Trapdoor Variants`), crafted the same way from their own trapdoor; iron ones open only by redstone.

## Tools

### Rift Signature

Right-click a spot, then another, to open a pair of rifts linked both ways. Used up.

Get it: dungeon chests (weight 20). Recipe, off by default: 4 iron ingots in a plus around an Ender Pearl.

### Stabilized Rift Signature

Like the Rift Signature, but never used up: each new link costs an Ender Pearl. A dispenser can re-link with it for free.

Get it: dungeon chests (weight 6). Recipe, off by default: 4 iron ingots in a plus around [Stable Fabric](#stable-fabric).

### Rift Remover

Right-click a rift to close it, and with it every rift within 6 blocks, one after another. 5 uses. Missing a rift shows the cores of rifts nearby. Recipe: 8 gold ingots around an Ender Pearl.

### Rift Stabilizer

Right-click a rift to stop it growing, eating blocks, spawning Endermen and spreading, for good, even if a door is set on it and taken off again. 6 uses. Missing a rift shows the cores of rifts nearby. Recipe: diamonds in the four corners, [Stable Fabric](#stable-fabric) in the middle.

### Rift Blade

A diamond-strength sword. Right-click a mob within 10 blocks to teleport next to it, or a rift within 7 blocks to put a [Transient Door](#transient-door) on it; each costs 3 durability. Repaired with [Stable Fabric](#stable-fabric).

Get it: grave chests (weight 10). Recipe: [Stable Fabric](#stable-fabric), [Stable Fabric](#stable-fabric), Blaze Rod in a column.

### Rift Key

Used on a door with a link, a new key locks it to itself; used again, it locks or unlocks it, and held on it, it takes the lock off. A locked door only opens for someone carrying its key. Recipe: Ender Pearl, gold ingot, gold ingot on a diagonal. Two keys in a column copy the top one's locks onto the bottom one.

## Materials

### World Thread

For [Stable Fabric](#stable-fabric). Get it: dropped by [rifts](#rift) eating blocks, and dungeon chests (weight 80, 2 to 12).

### Stable Fabric

For most dimensional doors and rift tools. Recipe: 8 World Thread around an Ender Pearl. `World Thread Requirement Level` lowers it to 4, 2 or 1.

### Limbo materials

From 6.x, for other mods to use; Dimensional Doors itself uses none.

| Item | Get it |
|---|---|
| Frayed Filament | Dropped by [Unraveled Fabric](#unraveled-fabric). |
| Infrangible Fiber | Dropped by [Solid Static](#solid-static). |
| Liminal Lint | 4 Frayed Filament, 2 by 2. |
| Enduring Fibers | 4 Infrangible Fiber, 2 by 2. |
| Fabric of Finality | Enduring Fibers, Dragon's Breath, Enduring Fibers in a row. Needs Et Futurum Requiem. |

### Music discs

Three discs from 6.x: Stevenrs11's Creepy, Firel's They Stare Back and Lachney's White Void. Get them: dungeon chests (weight 3 each).
