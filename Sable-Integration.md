# Sable Integration

If [Sable](https://modrinth.com/mod/sable) is installed, Endless Gravity automatically detects it and generates Minecraft datapacks for Sable's physics engine. Sable is optional — without it, gravity, atmosphere, and audio still work via the built-in tick handlers.

## How It Works

Endless Gravity generates `dimension_physics` JSON files with priorities above Sable's built-in 1000, so they take precedence. The datapack is generated on first world load (or when settings change on the config screen) and registered through a custom pack finder — no manual installation.

### End Dimension (`sable:the_end`)

A simple uniform physics file:

- **Gravity Y**: configurable (default `-4.0`)
- **Pressure**: `0.0` (vacuum)
- **Drag**: configurable (default `0.05`)
- **Priority**: `9999`

### Overworld Dimension (`sable:overworld`)

A dimension physics file with a **pressure function** generated from the configured atmosphere layers, so Sable's engine applies the correct gravity and pressure at every Y level:

- **Gravity Y**: configurable (default `-4.0`)
- **Pressure function**: maps all 8 `altitude:pressure` pairs from the config
- **Priority**: `2000`

## Configuration

See [[Configuration]] → *Sable Integration*. Settings only appear when Sable is loaded:

| Setting | Default | Description |
|---|---|---|
| The End | enabled | Generate `sable:the_end` physics |
| End Gravity Y | -4.0 | Downward pull (more negative = stronger) |
| End Pressure | 0.0 | Air pressure (vacuum) |
| End Drag | 0.05 | Air resistance |
| End Datapack Priority | 9999 | Overrides Sable's built-in 1000 |
| Overworld | enabled | Generate `sable:overworld` physics |
| Overworld Gravity Y | -4.0 | Downward pull |
| Overworld Datapack Priority | 2000 | Overrides Sable's built-in 1000 |

## Real Y Projection

Sable sub-levels use their own local Y coordinate system. Endless Gravity uses `EndlessGravityAPI.getRealY(...)` to project sub-level coordinates to global Overworld Y, so the pressure curve (gravity, muffle, temperature, oxygen) applies correctly regardless of sub-level altitude.

The projection:
1. For non-Sable dimensions (Overworld, End, Nether): returns the entity's actual Y
2. For `sable:*` dimensions: calls Sable's `projectOutOfSubLevel`, falling back to `logicalPose().position().y() + local Y` if projection fails

## Notes

- Datapacks are generated on first world load when Sable is present; changing Sable settings on the config screen regenerates them immediately
- Sable reads datapack values at world load — in-game changes require a restart or `/reload`
- The starship requires Sable: launch, separation, cruise, and landing all run as Sable rigid-body sub-level physics
- Atmosphere effects automatically apply inside Sable sub-levels in the Overworld dimension
