# Endless Gravity

**Endless Gravity** transforms the void into a true space experience. It adds a configurable pressure-curve atmosphere to the Overworld, low gravity to The End, a full starship flight system, and seamless integration with Sable's sub-level physics.

## Features

- **Overworld Atmosphere** — A continuous pressure curve (8 configurable altitude → pressure layers) drives everything: gravity weakens as you ascend, audio muffles, temperature freezes, and oxygen thins down to full vacuum at Y 3500
- **End & Sable Gravity** — Configurable upward force for players, items, arrows, projectiles, and falling blocks in The End
- **Fall Damage** — Three modes: vanilla, disabled, or velocity-based with configurable scale and minimum velocity (shared between The End and the Overworld)
- **Muffled Audio** — Low-pass audio filter in The End, smoothly interpolated from the pressure curve in the Overworld
- **Particle Physics** — Reduced particle gravity for a space-like feel
- **Starship** — Build a two-block rocket (Super Heavy booster + Starship upper stage), launch, separate in space, drift, and land with full engine audio
- **Stellar Suit** — Four-piece armor set; the chestplate carries an oxygen tank that drains at altitude and recharges at full pressure
- **Sable Compat** — Generates `dimension_physics` datapacks for The End and the Overworld from the same pressure curve
- **Modded Config Screen** — Cloth Config bundled; *All*, *The End*, *Overworld*, and *General* tabs
- **Addon API** — `EndlessGravityAPI` utilities (pressure, progress, Sable helpers, sub-level projection) plus the `gravity_immune` entity tag

## Quick Start

1. Install the mod on a NeoForge 1.21.1 server and client (Cloth Config is bundled — no manual install).
2. Join any world — The End has low gravity by default.
3. For Overworld space, fly up past Y=64 — the atmosphere is enabled by default and ramps to vacuum by Y=3500.
4. Wear a **Stellar Helmet + Chestplate** to survive thin air, or fly a **Starship**.
5. Optionally install [Sable](https://modrinth.com/mod/sable) for full physics-engine integration (required for the starship).

## Pages

- [[Configuration]] — All config options with defaults
- [[Atmosphere Layers]] — How the pressure curve works
- [[Addon API]] — API methods, tags, config sync
- [[Addon Development]] — Guide for modders
- [[Sable Integration]] — Datapack generation and physics
