# Commands, Multiplayer & Compatibility

## Commands

| Command | Permission | Description |
| :--- | :---: | :--- |
| `/stackcontrol reload` | Operator (level 2) | Reloads `config/stack-control.json` from disk without restarting and immediately broadcasts the updated rules to all connected players. |
| `/stackcontrol inspect` | Anyone | Inspects the item held in your main hand and prints its registry ID, original vanilla stack size, and active effective stack size. |

---

## Multiplayer, LAN & Essential Support

Stack Control must be installed on **both the server/host and all clients**.

- **Automatic Server-to-Client Sync:** Whenever a player joins a dedicated server, LAN world, or Essential-hosted world, the server sends its active `config/stack-control.json` rules via a custom Fabric networking payload.
- **Live Updates:** Running `/stackcontrol reload` on a dedicated server (or clicking **Save & Apply** as a LAN/singleplayer host) immediately pushes the new rules to all connected players.
- **Local Visual Preferences Preserved:** Your client-side visual toggles (`formatLargeNumbersInGui` and `showExactCountInTooltip`) are never overwritten by the server.
- **Clean Restore on Disconnect:** Leaving a multiplayer server automatically clears the server override and restores your local singleplayer `config/stack-control.json`.

---

## Redstone, Hoppers, Dispensers & Furnaces

- **Hoppers, Dispensers & Droppers:** Transfer items normally at 1 item per pulse/cooldown while respecting the increased container stack limits.
  - *Note on vanilla ImpulseSV-style item sorters:* Because comparator signal strength scales with container fullness percentage, a hopper holding stacks of `10,000` needs far more filter items to reach signal strength `3`. If you play with huge stack sizes, keep filterable items in mind or pair with a dedicated filter hopper mod.
- **Furnaces & Smelting:** Input, fuel, and output slots respect your configured stack sizes.
- **Companion Mod — [Pocket Shulkers](https://modrinth.com/mod/pocket-shulkers):** Pocket Shulkers' Vacuum, Filtered Vacuum, and Dispenser Shulker Boxes fully respect Stack Control's custom `maxStackSize` values.

---

## Safely Uninstalling from an Existing World

> [!WARNING]
> Vanilla Minecraft's item codec rejects saved stacks larger than vanilla limits (and hard-rejects anything above `99`).

If you decide to remove **Stack Control** from an existing world:
1. **Back up your world folder** first.
2. While Stack Control is still installed, split or empty any stacks exceeding vanilla limits (`> 64` for standard blocks/items, `> 16` for pearls/snowballs/signs, `> 1` for potions/beds/buckets) across players, chests, barrels, and Shulker Boxes.
3. Save and quit, then remove the `.jar` from `mods/`.
