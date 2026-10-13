# Configuration

Open the config screen from:

- **NeoForge** — *Mods → Endless Gravity → Config*
- **Fabric** — *Mod Menu → Endless Gravity → Config* (needs [Mod Menu](https://modrinth.com/mod/modmenu) and [Cloth Config](https://modrinth.com/mod/cloth-config))

The screen uses Cloth Config (bundled on NeoForge) with four tabs: **All**, **The End**, **Overworld** and **General**. Entries are colour-coded (white = primary, gray = secondary, blue = group header, amber = requires a restart) and each can be reset individually.

All **gameplay** values are synced from server to client on login. Audio filter gains, particle gravity and custom dimensions are **client-only** and always come from your own config (see [[Addon API#Config Sync]]).

Offsets are **upward impulses per tick**. Vanilla gravity is about `0.08` per tick downward, so any offset below `0.08` still leaves a small residual pull — the entities never reach perfect zero-G.

---

## General

| Setting | Default | Range | Description |
|---|---|---|---|
| Fall Damage Mode | `Disabled` | Normal / Disabled | Fall damage for **players** in The End and Sable dimensions |
| Mob Fall Damage Mode | `Disabled` | Normal / Disabled | Fall damage for **mobs** in The End and Sable dimensions |
| Gravity Immune Entities | *(empty)* | list of entity IDs | Extra entity IDs (e.g. `minecraft:zombie`) excluded from reduced gravity, in addition to the `gravity_immune` tag. Applies to living entities only |

The Overworld always uses vanilla fall damage except above *No Fall Damage Above* (see below).

---

## The End

### Gravity

| Setting | Default | Range | Description |
|---|---|---|---|
| End Gravity | `ON` | toggle | Master switch for End gravity; off = vanilla gravity for everything |
| Player Gravity Offset | `0.055` | 0–0.07 | Upward force per tick for players |
| Item Gravity Offset | `0.025` | 0–0.035 | Upward force per tick for dropped items |
| Arrow Gravity Offset | `0.03` | 0–0.04 | Upward force per tick for arrows and tridents |
| Thrown Projectile Offset | `0.018` | 0–0.025 | Upward force per tick for thrown projectiles |
| Block Gravity | `ON` | toggle | Reduced gravity for falling blocks |
| Falling Block Offset | `0.035` | 0–0.1 | Upward force per tick for sand, gravel, anvils, dragon eggs… |
| Particle Gravity Offset | `0.1` | 0–0.5 | Upward acceleration per tick for particles; `0.08` floats, lower falls, higher rises |

### Audio

| Setting | Default | Range | Description |
|---|---|---|---|
| Low-Pass Filter | `ON` | toggle | Muffle The End's audio like being underwater |
| Audio Filter Gain | `0.35` | 0–1 | Filter volume; lower = heavier blanket |
| Audio Filter Gain HF | `0.25` | 0–1 | How much high-frequency sound survives (lower = duller) |

The audio filter settings require a restart.

### Sable (NeoForge + [Sable](https://modrinth.com/mod/sable) only)

| Setting | Default | Range | Description |
|---|---|---|---|
| End Sable Gravity | `ON` | toggle | Generate `sable:the_end` physics; off = Sable's own defaults |
| Gravity Y | `-4.0` | -20–0 | Downward pull (more negative = stronger) |
| Pressure | `0.0` | 0–10 | Air pressure (0 = vacuum) |
| Drag | `0.05` | 0–10 | Air resistance |
| Datapack Priority | `9999` | 1–9999 | Must beat Sable's built-in 1000 |

See [[Sable Integration]] for details.

---

## Overworld

### Atmosphere

| Setting | Default | Range | Description |
|---|---|---|---|
| Enable Atmosphere | `ON` | toggle | Master switch for Overworld altitude physics (also inside Sable sub-levels) |
| Entity Gravity | `ON` | toggle | Apply the atmosphere's gravity ramp to entities |
| Max Gravity Offset | `0.075` | 0–0.1 | Upward force at full vacuum on the layered curve (`progress × max`). Keep under vanilla `0.08` so a residual pull remains |
| No Fall Damage Above | `400` | 64–3500 | Above this Y, fall damage is cancelled |
| Muffle Gain | `0.01` | 0–1 | Low-pass gain at full vacuum (interpolated from 1.0 at the ground) |
| Muffle Gain HF | `0.005` | 0–1 | High-frequency part of the muffle |

> **Entity gravity in the Overworld** is resolved per dimension. The shipped `dimensions.json` gives the Overworld an atmosphere entry (base 64, max 3500, peak 0.075), so gravity ramps **linearly** between those altitudes and the `Max Gravity Offset` above only applies to dimensions without their own entry. See [[Atmosphere Layers]] and [[Custom Dimensions]].

### Atmosphere Layers

Eight `altitude:pressure` pairs (altitude -64–4000, pressure 0–2) defining the pressure curve. See [[Atmosphere Layers]]. Default curve:

| Altitude (Y) | Pressure |
|---|---|
| -64 | 1.25 |
| 64 | 1.0 |
| 400 | 0.5 |
| 900 | 0.2 |
| 1200 | 0.08 |
| 1800 | 0.01 |
| 2500 | 0.001 |
| 3500 | 0.0 |

### Sable (NeoForge + Sable only)

| Setting | Default | Range | Description |
|---|---|---|---|
| Overworld | `ON` | toggle | Generate `sable:overworld` physics (deleted automatically if Cosmonautics is installed) |
| Datapack Priority | `2000` | 1–9999 | Must beat Sable's built-in 1000 |

---

## File-only options

A few values are read from the config file but are **not** shown in the screen. Edit them by hand and reload/restart:

| Key | Default | Description |
|---|---|---|
| `enablePlayerGravity` | `true` | Toggle player gravity in The End (offset `0` also disables it) |
| `enableItemGravity` | `true` | Toggle dropped-item gravity |
| `enableArrowGravity` | `true` | Toggle arrow/triden gravity |
| `enableThrownGravity` | `true` | Toggle thrown-projectile gravity |
| `enableMobGravity` | `true` | Reduced gravity for mobs in The End |
| `mobGravityOffset` | `0.025` | Upward force per tick for mobs (0–0.035) |

Per-dimension overrides live in a separate file — see [[Custom Dimensions]].

---

## Config Sync

All gameplay-affecting settings (End gravity, fall damage, atmosphere) are synced from server to client on login via `ConfigSyncPayload`.

- **Server side** — uses the server's config
- **Client side** — overrides the local config with the server's values for that session
- **Client-only** settings (audio filter gains, particle gravity, custom dimensions) always come from the local config

While connected to a remote server the synced values are applied in memory and your own values are restored on disconnect — synced values are **never** written to your config file. Addons can read `Config.COMMON` directly; see [[Addon API]].
