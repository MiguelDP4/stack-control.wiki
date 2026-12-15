# Configuration & Rule Priority

Stack Control stores its configuration in:

```text
config/stack-control.json
```

You can edit this file directly with any text editor (and apply changes live using `/stackcontrol reload`), or configure everything visually inside Minecraft via **Mod Menu**.

---

## Rule Priority Order (Highest → Lowest)

When determining the maximum stack size of any item, Stack Control evaluates rules in this exact order — **the first matching rule wins**:

| Priority | Rule Layer | Description |
| :---: | :--- | :--- |
| **1** | **Safety Guards** | If `keepDamageableItemsAtOne` is `true`, items with durability (tools, weapons, armor, elytra) stay at `1`. If `keepContainerItemsAtOne` is `true`, container items (Shulker Boxes, Bundles) stay at `1`. |
| **2** | **`itemOverrides`** | Exact registry ID match, e.g. `"minecraft:ender_pearl": 64` or `"minecraft:cobblestone": 10000`. |
| **3** | **`tagOverrides`** | Any vanilla or modded item tag, e.g. `"#minecraft:planks": 256` or `"#c:ingots": 512`. |
| **4** | **`categoryOverrides`** | One of the 12 built-in item categories (see table below). |
| **5** | **`rulesByVanillaStackSize`** | Global fallback mapped from the item's original vanilla stack size (`"64"`, `"16"`, or `"1"`). |

Every resolved value is clamped between `1` and `maxAllowedStackSize` (hard cap: `1,000,000`).

---

## General Options

| Key | Type | Default | Description |
| :--- | :---: | :---: | :--- |
| `enabled` | `boolean` | `true` | Master switch. Set to `false` to revert all stack sizes to vanilla without uninstalling the mod. |
| `maxAllowedStackSize` | `int` | `1000000` | Global upper cap (`1` – `1,000,000`). |
| `keepDamageableItemsAtOne` | `boolean` | `true` | Prevents tools, armor, and other durability items from stacking (avoids unintended durability loss or duplication quirks). |
| `keepContainerItemsAtOne` | `boolean` | `true` | Prevents Shulker Boxes, Bundles, and other inventory-holding items from stacking. |
| `formatLargeNumbersInGui` | `boolean` | `true` | *(Client-side visual preference)* Displays compact counts (`1.2K`, `10K`, `1M`) in inventory slots. Preserved locally even on multiplayer servers. |
| `showExactCountInTooltip` | `boolean` | `true` | *(Client-side visual preference)* Shows the exact count and max stack (`Stack: 12,450 / 1,000,000`) in item tooltips. Preserved locally even on multiplayer servers. |

---

## Built-in Categories (`categoryOverrides`)

Set a category to `0` (or remove its key) to let those items fall through to `rulesByVanillaStackSize`.

| Category Key | Default | Covers |
| :--- | :---: | :--- |
| `potions` | `16` | Potions, Splash Potions, Lingering Potions |
| `stewsAndSoups` | `16` | Mushroom Stew, Rabbit Stew, Beetroot Soup, Suspicious Stew |
| `buckets` | `16` | Empty Buckets, Water/Lava/Milk/Powder Snow Buckets |
| `boatsAndMinecarts` | `16` | Boats, Chest Boats, Rafts, and all Minecart variants |
| `beds` | `16` | All 16 colored Beds |
| `enchantedBooks` | `16` | Enchanted Books (matching enchantments stack together) |
| `musicDiscs` | `16` | All Music Discs |
| `saddlesAndHorseArmor` | `16` | Saddles and Horse Armor |
| `snowballsAndEggs` | `64` | Snowballs and Eggs |
| `enderPearls` | `64` | Ender Pearls |
| `signs` | `64` | Signs and Hanging Signs |
| `banners` | `64` | All Banners |

---

## Default `config/stack-control.json`

```json
{
  "enabled": true,
  "maxAllowedStackSize": 1000000,
  "keepDamageableItemsAtOne": true,
  "keepContainerItemsAtOne": true,
  "formatLargeNumbersInGui": true,
  "showExactCountInTooltip": true,
  "rulesByVanillaStackSize": {
    "64": 64,
    "16": 64,
    "1": 1
  },
  "categoryOverrides": {
    "potions": 16,
    "stewsAndSoups": 16,
    "buckets": 16,
    "boatsAndMinecarts": 16,
    "beds": 16,
    "enchantedBooks": 16,
    "musicDiscs": 16,
    "saddlesAndHorseArmor": 16,
    "snowballsAndEggs": 64,
    "enderPearls": 64,
    "signs": 64,
    "banners": 64
  },
  "tagOverrides": {
    "#minecraft:beds": 16
  },
  "itemOverrides": {
    "minecraft:ender_pearl": 64,
    "minecraft:totem_of_undying": 1
  }
}
```
