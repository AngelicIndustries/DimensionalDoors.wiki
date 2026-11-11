Two enchantments from 6.x. Neither comes from an enchanting table: both come only as books from dungeon chests (see [[Loot]]), to be put on with an anvil.

## Transcendent

Bows, one level. Arrows from the bow hit Endermen instead of the Enderman teleporting away, and stop in them.

## Trepidation

Chestplates, levels I to III; books come at any of the three. While a hostile mob is within 5 blocks per level (5, 10 or 15), the wearer hears a heartbeat, even through walls: a beat every 2 seconds at the edge of that range, every 0.6 seconds right beside it. Only the wearer hears it.

## Options

In the `enchantments` section of the [[Configuration]]:

| Option | Default | Effect |
|---|---|---|
| `Transcendent ID` | `170` | Enchantment ID; -1 leaves Transcendent out. |
| `Trepidation ID` | `171` | The same for Trepidation. |
| `Trepidation Mobs` | `*` | Mobs Trepidation senses, by entity name: `*` is every mob the game counts as hostile, a name adds one, `-name` takes one out. |

`Transcendent or Trepidation Book Loot Weight` in the `loot` section sets how often the books turn up.

With DragonAPI, which rewrites the Enderman code Transcendent relies on, Transcendent works through DragonAPI's own Enderman event instead.
