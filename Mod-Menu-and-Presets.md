# Mod Menu UI & Quick Presets

If you have [Mod Menu](https://modrinth.com/mod/modmenu) installed, you can configure **Stack Control** completely in-game without touching JSON files:

> **Pause Menu / Title Screen → Mods → Stack Control → Configure**

The screen uses native Minecraft 26.4 widgets and requires **no extra library mods**.

---

## The 4 Configuration Tabs

1. **General**
   - **Quick Presets** row (1-click switching between 4 balanced profiles).
   - Master `Enabled` toggle, global `Max Allowed Stack Size`, Safety Guards (`Keep Damageable Items at 1`, `Keep Container Items at 1`), and client visual toggles (`Compact GUI Numbers`, `Exact Count in Tooltip`).
   - **Vanilla Base Size Rules** for items originally stacking to `64`, `16`, and `1`.
2. **Categories**
   - Adjust all 12 built-in item categories (`potions`, `buckets`, `beds`, `enchantedBooks`, `signs`, `banners`, etc.).
   - Setting a category to `0` removes the override so it falls back to the base vanilla stack size rule.
3. **Items**
   - Add, edit, or delete exact item ID overrides (e.g. `minecraft:cobblestone` → `10000`, `minecraft:totem_of_undying` → `1`).
4. **Tags**
   - Add, edit, or delete item tag overrides (e.g. `#minecraft:planks` → `256`, `#minecraft:logs` → `512`).

### Bottom Action Bar
- **Reset:** Restores default `Vanilla+` settings in the draft.
- **Open JSON:** Opens `config/stack-control.json` directly in your system's default editor.
- **Cancel:** Closes the screen without saving.
- **Save & Apply:** Writes `config/stack-control.json` and immediately applies the rules (and broadcasts them to connected players if you are hosting a LAN/integrated server).

---

## 1-Click Quick Presets

Clicking a preset populates the draft values immediately (click **Save & Apply** to confirm):

| Preset | Vanilla `64` | Vanilla `16` | Vanilla `1` | Categories | Banners & Signs | Ender Pearls | Totem of Undying |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Vanilla+** | `64` | `64` | `1` | `16` | `64` | `64` | `1` |
| **Builder 256** | `256` | `64` | `1` | `16` | `64` | `64` | `1` |
| **Mega 10K** | `10,000` | `1,000` | `1` | `64` | `64` | `1,000` | `1` |
| **Max 1M** | `1,000,000` | `1,000,000` | `1` | `1,000` | `1,000` | `1,000,000` | `1` |

*All 4 presets keep `keepDamageableItemsAtOne = true` and `keepContainerItemsAtOne = true` for safety.*

---

## Compact GUI Numbers & Tooltips

When stacks exceed `999`:
- **Slot counter** automatically abbreviates to compact notation (`1.2K`, `10K`, `901K`, `1M`) and dynamically scales the font size for 3- and 4-character strings so numbers never overflow outside the 16×16 slot box.
- **Item tooltip** displays the exact count (`Stack: 12,450 / 1,000,000`) whenever you hover over an item with a modified stack size or count above `64`.
