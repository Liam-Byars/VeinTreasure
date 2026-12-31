# VeinTreasure

A Fabric mod for Minecraft **26.4.x** that combines configurable **vein mining**, **biome- and depth-scaled treasure drops**, **expanded/infinite item stacking**, and **paged endless storage**.

## Features

- **Vein Mining**
  - Chain-mines matching blocks (ores by default) with configurable radius, max chain length, delay, cooldown, sneak mode (`off`, `on`, `inverted`), durability usage, hunger cost, exact block matching, and drop/XP merging.
  - Supports direct block/tag whitelists and configurable block groups with per-group tool restrictions (`ores`, `logs`, `stone`).
- **Biome & Depth Treasure Barrels**
  - Mining blocks can spawn treasure barrels scaled by depth and player mining progression.
  - Rolls tiered loot (`common`, `rare`, `epic`, `legendary`, `mythical`) plus a biome-specific loot table and a custom enchanted treasure item with tier styling and biome origin lore.
  - Includes **209** dedicated biome loot tables covering vanilla Minecraft (**41**), **Terralith** (**100**), and **Biomes O' Plenty** (**68**), plus **25** biome-category fallback tables.
- **Custom Items**
  - Tiered right-click treasure pouches (`common_treasure_pouch`, `rare_treasure_pouch`, `epic_treasure_pouch`, `legendary_treasure_pouch`, `mythical_treasure_pouch`)
  - Utility relics: `vein_charm`, `storage_core`
  - Materials/currency: `treasure_coin`, `ancient_relic_shard`, `mythic_essence`
- **Infinite Item Stacks**
  - Configurable global stack limit (up to `2,147,483,647`), optional stacking for normally unstackable items, and compact count rendering in the UI.
- **Paged Endless Storage**
  - Per-player persistent storage accessible via `/vt inv` commands or the **Pages** button in the inventory screen.
- **In-Game Configuration**
  - Accessible from the **VT** button in the inventory screen or edited directly in `config/veintreasure.json`.

## Requirements

- **Minecraft:** `~26.4` (`26.4.1`)
- **Fabric Loader:** `>=0.18.4`
- **Fabric API:** `>=0.170.0+26.4.1`
- **Java:** `>=25`

### Optional / Suggested Mods

- [Biomes O' Plenty](https://modrinth.com/mod/biomes-o-plenty)
- [Terralith](https://modrinth.com/mod/terralith)

> Dedicated biome loot tables for both mods use vanilla and VeinTreasure items only, so VeinTreasure works cleanly with or without them installed.

## Commands

| Command | Description |
| --- | --- |
| `/vt toggle` | Toggle vein mining on/off |
| `/vt status` | Show current VeinTreasure settings |
| `/vt reload` | Reload `config/veintreasure.json` |
| `/vt veinminer settings ...` | View or modify vein-miner settings (`mustSneak`, `cooldown`, `delay`, `maxChain`, `radius`, `allBlocks`, `needCorrectTool`, `mergeItemDrops`, `xpMerge`, `decreaseDurability`, `matchExactBlockOnly`, `hungerPerBlock`) |
| `/vt veinminer blocks <list\|add\|remove> ...` | Manage the direct block/tag whitelist |
| `/vt veinminer groups ...` | Manage block groups and allowed tools |
| `/vt stacks <toggle\|enabled\|size\|max\|unstackables\|compact> ...` | Configure expanded/infinite item stacking |
| `/vt treasure <toggle\|enabled\|despawn\|rolls\|chance\|give> ...` | Configure treasure drops or give a tiered treasure item |
| `/vt inv [page]` | View a page of your endless storage |
| `/vt inv deposit` | Deposit the item stack held in your main hand |
| `/vt inv withdraw <itemId> <count>` | Withdraw items from your endless storage |

*(Admin/gamemaster permission is required for configuration, toggle, reload, and give commands; `/vt inv` is available to all players.)*

## Building from Source

```bash
./gradlew build
```

The built mod jar is output to `build/libs/veintreasure-<version>.jar` (currently `veintreasure-0.1.20.jar`).

## License

Copyright (c) 2026 Liam Byars. **All Rights Reserved.**

See [LICENSE](LICENSE) for full terms.
