# How It Works

Endless Gravity answers one question every tick for every candidate entity: **"what upward offset, if any, should I add to this entity's velocity?"** That question is answered in a single place (`GravityResolver`), so the addon API and the mod's own behaviour can never disagree.

## Channels

Every entity maps to one **channel**, which decides which config values apply:

| Channel | Entities | Config values |
|---|---|---|
| `PLAYER` | `Player` | `playerGravityOffset` |
| `MOB` | any other `LivingEntity` | `mobGravityOffset` |
| `ITEM` | `ItemEntity` | `itemGravityOffset` |
| `ARROW` | `AbstractArrow` (arrows, tridents) | `arrowGravityOffset` |
| `THROWN` | `ThrowableProjectile` (snowballs, pearls…) | `thrownGravityOffset` |
| `BLOCK` | `FallingBlockEntity` | `blockGravityOffset` |

Anything else has no channel and is never touched.

## Preconditions

Before applying, an entity is skipped when any of these hold:

- it is on the ground or in water
- it is immune (the `gravity_immune` tag, or the `gravityImmuneEntities` list for living entities)
- (players) elytra-flying or in creative/spectator flight
- (mobs) elytra-flying, or self-propelled/anchored — flying animals, flying mobs, flying move controls, passengers, climbing, in lava, sleeping, `noGravity`

## Resolution Order

The base offset is the first rule that matches:

1. **Custom dimension gravity** — a `dimensions.json` entry with `enableCustomGravity` (players and mobs only)
2. **Atmosphere** — the built-in Overworld 8-layer curve, or another dimension's own atmosphere entry
3. **The End** — built-in End gravity

Then every registered **modifier** runs (highest priority first, then the entity's own), and the final offset is applied with `setDeltaMovement(delta + (0, offset, 0))`, capped so it never exceeds the entity's own gravity. See [[Addon API]] for modifiers.

## Application Points

| Side | Who | Mechanism |
|---|---|---|
| Server | Players | Server tick (Fabric) / entity tick (NeoForge) |
| Server | Mobs | `LivingEntity` mixin (Fabric) / entity tick (NeoForge) |
| Client | Local player | Client tick (prediction) |
| Both | Items, arrows, thrown, falling blocks | Entity mixins |

- **Server-authoritative.** On NeoForge the entity-tick handler skips the logical client so the local player isn't pushed twice in singleplayer.
- **Pause guard.** While the game/server is paused, gravity is not applied, which prevents velocity from accumulating during the loading screen.
- **Client prediction.** The local player's reduced gravity is also applied client-side so movement feels smooth; the server remains the source of truth.

## Fall Damage

Fall damage is handled separately from gravity:

- In **The End** (and Sable dimensions) it follows `fallDamageMode` (players) and `mobFallDamageMode` (mobs).
- In the **Overworld** it is vanilla, except above `noFallDamageAltitude`.
- A dimension with its own atmosphere cancels fall damage above its `atmosphereMaxAltitude`.
- On NeoForge these rules are skipped for the Overworld while Create: Cosmonautics is installed.

## Config Sync

The server sends its gameplay config to each client on login (`ConfigSyncPayload`). Clients apply the server's values for that session and restore their own on disconnect; synced values are never written to the client's config file. Client-only settings (audio filters, particle gravity, custom dimensions) always come from the local config.
