# Endless Gravity

**Endless Gravity** transforms the void into a true space experience. It adds layered atmospheric physics to the Overworld, configurable low gravity to The End, and seamless integration with Sable's sub-level system.

## Features

- **Overworld Atmosphere** — Realistic layered physics as you ascend: gravity weakens, muffling increases, drag fades, temperature drops, oxygen thins. Full inertia (no drag) above the Kármán line (Y=1800).
- **End & Sable Gravity** — Configurable upward force for players, items, arrows, projectiles, and falling blocks in The End and Sable dimensions.
- **Fall Damage** — Three modes: vanilla, disabled, or velocity-based with configurable scale.
- **Muffled Audio** — Low-pass audio filter in The End, with smooth interpolation in Overworld space layers.
- **Particle Physics** — Reduced particle gravity for a space-like feel.
- **Sable Compat** — Generates dimension datapacks for Sable's physics engine, including Overworld pressure/gravity layers.
- **Full Addon API** — Cancellable events, `EndlessGravityAPI` utility class, and automatic server→client config sync.

## Quick Start

1. Install the mod on a NeoForge 1.21.1 server and client.
2. Join any world — The End has low gravity by default.
3. For Overworld space, enable `Atmosphere Enabled` in config and fly up past Y=64.
4. Optionally install [Sable](https://modrinth.com/mod/sable) for full physics engine integration.

## Pages

- [[Configuration]] — All config options with defaults
- [[Addon API]] — Events, API methods, config sync
- [[Sable Integration]] — Datapack generation and physics
- [[Atmosphere Layers]] — Detailed layer system explanation
