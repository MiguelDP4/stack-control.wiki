# Welcome to the Stack Control Wiki

**Stack Control** is a Fabric mod for **Minecraft 26.4** that lets you customize item stack sizes all the way up to **`1,000,000`** per stack — complete with a native in-game **Mod Menu** configuration screen, 1-click presets, auto-scaled slot numbers, and automatic multiplayer synchronization.

> **Links:** [Modrinth](https://modrinth.com/mod/stack-control) · [GitHub Repo](https://github.com/MiguelDP4/stack-control) · [Releases](https://github.com/MiguelDP4/stack-control/releases) · [Issue Tracker](https://github.com/MiguelDP4/stack-control/issues)

---

## What Stack Control Does

Vanilla Minecraft caps item stacks at `64`, `16`, or `1` (and hard-caps component stack sizes at `99`). **Stack Control** lifts that cap cleanly across:

- **Player inventories, hotbars, and crafting grids**
- **Chests, barrels, Shulker Boxes, hoppers, dispensers, droppers, and furnaces**
- **World save/load codecs** (oversized stacks persist safely across restarts)
- **Dropped `ItemEntity` stacks** on the ground (items merge properly up to your configured stack limit)

### Key Highlights
- **Zero Extra Library Dependencies:** The native 4-tab configuration UI is built directly with Minecraft 26.4 widgets — no Cloth Config or YACL required.
- **4 One-Click Presets:** Switch instantly between **Vanilla+**, **Builder 256**, **Mega 10K**, and **Max 1M**.
- **Clean Slot Rendering:** Large numbers automatically format compactly (`1.2K`, `10K`, `901K`, `1M`) and scale down to fit cleanly inside 16×16 slots, while item tooltips display the exact stack count (`Stack: 12,450 / 1,000,000`).
- **Multiplayer & LAN Sync:** Server/host rules sync automatically to joining clients and restore your local config when you disconnect.
- **Bilingual (EN / ES):** Automatically follows your Minecraft language (`en_us`, `es_es`, `es_mx`).

---

## Installation

1. Install **Fabric Loader `>= 0.20.1`** for **Minecraft 26.4**.
2. Download and install [Fabric API](https://modrinth.com/mod/fabric-api).
3. *(Optional, recommended)* Install [Mod Menu](https://modrinth.com/mod/modmenu) to access the in-game configuration screen.
4. Drop the **Stack Control** `.jar` into your `mods/` folder.
5. Launch the game — `config/stack-control.json` is generated automatically on first run.

---

## Wiki Pages

- **[[Configuration and Priority|Configuration-and-Priority]]** — Full `config/stack-control.json` reference, all 12 built-in categories, and exact rule priority order.
- **[[Mod Menu and Presets|Mod-Menu-and-Presets]]** — Walkthrough of the 4-tab in-game UI, quick presets, and GUI number formatting.
- **[[Commands and Multiplayer|Commands-and-Multiplayer]]** — `/stackcontrol` commands, server/LAN/Essential syncing, redstone/hopper behavior, and safe uninstallation.

---

> [!WARNING]
> **Before Uninstalling from an Existing World:** Vanilla Minecraft rejects any saved `ItemStack` whose count exceeds vanilla limits (especially stacks above `99`, or items exceeding their vanilla max such as `64` Ender Pearls or `16` Potions). Removing **Stack Control** while oversized stacks exist in inventories or chests will cause Minecraft to discard those stacks when loading the world. Always **back up your world** or split oversized stacks down to vanilla limits before uninstalling.
