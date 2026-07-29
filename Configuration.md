# Configuration

Open the mod settings from the NeoForge mod list. All gameplay-affecting values are synced from server to client on login.

---

## Atmosphere (Overworld & Sable Overworld)

Controls the layered atmospheric system above Y=64. Disable to use only End/Sable gravity in these dimensions.

| Setting | Default | Range | Description |
|---|---|---|---|
| Atmosphere Enabled | `false` | toggle | Enable layered atmosphere physics (gravity, drag, muffling, temperature, oxygen) |
| Gravity Max | `0.07` | 0–0.2 | Maximum upward gravity offset at space (Y ≥ 3500). Interpolated from 0 at Y=64 |
| Muffle Gain | `0.1` | 0–1 | Low-pass filter volume at space (interpolated from 1.0 at Y=64) |
| Muffle Gain HF | `0.05` | 0–1 | Low-pass filter high-frequency gain at space |
| Drag | `1.0` | 0–2 | Drag compensation strength. 0 = no compensation (full vanilla drag), 1 = full compensation at space, >1 = overdrive |
| Temperature Enabled | `true` | toggle | Apply freezing damage above the stratopause (Y=900) |
| Oxygen Enabled | `true` | toggle | Apply suffocation above the Kármán line (Y=1800) |

**Layer boundaries** (interpolated linearly between each pair):

| Layer | Y level | Description |
|---|---|---|
| Base | 64 | Sea level; atmosphere begins here |
| Tropopause | 400 | End of troposphere |
| Stratopause | 900 | End of stratosphere; temperature peaks here |
| Mesopause | 1200 | Coldest point |
| Kármán Line | 1800 | Edge of space; oxygen ends, drag reaches zero |
| Space | 2500 | Full space environment |
| Deep Space | 3500 | Maximum effect plateau |

---

## The End

| Setting | Default | Description |
|---|---|---|
| Player Gravity Offset | `0.055` | Upward force per tick for players |
| Item Gravity Offset | `0.025` | Upward force per tick for dropped items |
| Arrow Gravity Offset | `0.03` | Upward force per tick for arrows/tridents |
| Thrown Projectile Offset | `0.018` | Upward force per tick for other projectiles |
| Falling Block Offset | `0.035` | Upward force per tick for sand, gravel, anvils, dragon eggs |
| Particle Multiplier | `0.3` | 0 = no particle gravity, 1 = vanilla |
| Fall Damage Mode | `Velocity-Based` | `Normal` / `Disabled` / `Velocity-Based` |
| Audio Filter Gain | `0.4` | Low-pass filter volume (lower = more muffled) |
| Audio Filter Gain HF | `0.3` | Low-pass filter high-frequency volume |

**Fall Damage — Velocity-Based mode settings:**

| Setting | Default | Description |
|---|---|---|
| Fall Damage Min Velocity | `0.5` | Minimum vertical velocity to take damage |
| Fall Damage Velocity Scale | `2.0` | Damage = velocity × scale |

---

## Sable Integration

Shown when [Sable](https://modrinth.com/mod/sable) is installed.

### Overworld Dimension

| Setting | Default | Description |
|---|---|---|
| Overworld | enabled | Generate `sable:overworld` dimension physics |
| Gravity Y | `-4.0` | Downward pull (more negative = stronger) |
| Pressure Function | auto | Matches all 8 atmosphere layers |
| Drag Terrain | `0.0` | Drag near terrain |
| Drag Space | `0.0` | Drag in space |
| Datapack Priority | `1001` | Must exceed Sable's 1000 to override |

### End Dimension

| Setting | Default | Description |
|---|---|---|
| The End | enabled | Generate `sable:the_end` dimension physics |
| Gravity Y | `-4.0` | Downward pull |
| Pressure | `0.0` | 0 = no pressure |
| Drag | `0.05` | Air resistance |
| Datapack Priority | `1001` | Must exceed Sable's 1000 to override |

> **Note:** Sable reads datapack values at world load. Changes require a restart or `/reload`.

---

## Config Sync

All settings in **Atmosphere** and **The End** sections are synced from server to client on login. Client-only settings (audio filter gains) remain local.
