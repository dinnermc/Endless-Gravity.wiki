# Configuration

Open the mod settings from the NeoForge mod list. All values can be toggled and adjusted per-option.

## The End

| Setting | Default | Description |
|---|---|---|
| Player Gravity Offset | 0.055 | Upward force per tick. Higher = less gravity |
| Item Gravity Offset | 0.025 | Upward force per tick for items |
| Arrow Gravity Offset | 0.03 | Upward force per tick for arrows/tridents |
| Thrown Projectile Offset | 0.018 | Upward force per tick for thrown projectiles |
| Falling Block Offset | 0.035 | Upward force per tick for sand, gravel, anvils, dragon eggs |
| Particle Multiplier | 0.3 | 0 = no gravity, 1 = vanilla |
| Fall Damage Mode | Velocity-Based | Normal / Disabled / Velocity-Based |
| Audio Filter Gain | 0.4 | Low-pass filter volume (lower = more muffled) |
| Audio Filter Gain HF | 0.3 | Low-pass filter high-frequency volume |

## Overworld Layers

| Setting | Default | Description |
|---|---|---|
| Enable Overworld Gravity | false | Enable layered gravity above a Y threshold |
| Start Y | 1000 | Y level where layers begin |
| Layer Height | 500 | Blocks per layer |
| Max Layers | 4 | Maximum layers before plateau |
| Force Per Layer | 0.02 | Continuous upward force per layer (clamped to 0.08) |
| Muffle Gain | 0.2 | Low-pass gain at max layers (interpolated from 1.0 at ground) |
| Muffle Gain HF | 0.1 | Low-pass high-frequency gain at max layers |

> All gameplay-affecting config values are synced from server to client on login.
