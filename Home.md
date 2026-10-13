# Endless Gravity

**Endless Gravity** adds low gravity to The End and a continuous, altitude-based atmosphere to the Overworld. It runs on **Fabric** and **NeoForge** for Minecraft 1.21.1, with the same config and behaviour on both (see [[Loader Differences]] for the few exceptions).

| | |
|---|---|
| **Minecraft** | 1.21.1 |
| **Loaders** | Fabric (Fabric Loader 0.16+) · NeoForge 21.1+ |
| **Downloads** | [Modrinth](https://modrinth.com/mod/endless-gravity) · [GitHub Releases](https://github.com/dinnermc/Endless-Gravity/releases) |
| **License** | Apache 2.0 |

## Features

- **The End** — reduced gravity for players, mobs, dropped items, arrows/tridents, thrown projectiles and falling blocks, each with its own configurable offset
- **Overworld atmosphere** — a continuous pressure curve (8 configurable `altitude:pressure` layers) weakens gravity and muffles audio above Y 64, ramping to full vacuum by Y 3500
- **Fall damage** — normal or disabled in The End (and Sable dimensions), with separate player and mob modes, and no fall damage above a configurable altitude in the Overworld
- **Muffled audio** — a low-pass filter in The End and a height-driven one in the Overworld, both following the pressure curve
- **Custom dimensions** — opt any dimension into reduced gravity and/or the atmosphere curve via `config/endless_gravity/dimensions.json`
- **Config screen** — Cloth Config (bundled) with *All*, *The End*, *Overworld* and *General* tabs
- **Addon API** — a stable `GravityApi` to query the gravity an entity gets and to change or cancel it, plus the `endless_gravity:gravity_immune` tag
- **Sable integration** (NeoForge only) — physics datapacks generated automatically for The End and the Overworld
- **Server-friendly** — works on a dedicated server; gameplay config is synced to clients on login

## Quick Start

1. Install the right build for your loader (see [[Installation]]).
2. Launch the game — The End already has low gravity by default.
3. For Overworld space, fly above Y 64: gravity eases off and audio muffles, reaching vacuum around Y 3500.
4. Open the config screen to tune every offset, the pressure curve and fall damage:
   - NeoForge — *Mods → Endless Gravity → Config*
   - Fabric — *Mod Menu → Endless Gravity → Config*

## Pages

- [[Installation]] — downloads, requirements, file locations
- [[Configuration]] — every option with defaults and ranges
- [[Atmosphere Layers]] — how the pressure curve works
- [[Custom Dimensions]] — opt your own dimensions into the system
- [[Loader Differences]] — Fabric vs NeoForge
- [[Addon API]] — the stable `GravityApi`, tags, config sync
- [[Addon Development]] — guide for modders
- [[How It Works]] — resolution pipeline and application points
- [[Sable Integration]] — datapack generation and physics (NeoForge)
- [[Troubleshooting]] — common questions and fixes
