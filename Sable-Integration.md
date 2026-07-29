# Sable Integration

If [Sable](https://modrinth.com/mod/sable) is installed, Endless Gravity automatically detects it and generates Minecraft datapacks for Sable's physics engine.

## How It Works

Endless Gravity generates dimension physics JSON files at priority level 1001 (above Sable's built-in 1000), so they take precedence.

### Overworld Dimension (`sable:overworld`)

A custom dimension physics file is generated with a **pressure function** that matches all 8 atmosphere layers. This allows Sable's physics engine to apply the correct gravity, drag, and pressure at every Y level.

- **Gravity Y**: configurable (default -4.0)
- **Pressure function**: maps Y levels 64, 400, 900, 1200, 1800, 2500, 3500 to the corresponding atmosphere pressure
- **Drag**: 0.0 at all layers (drag is handled by Endless Gravity's compensation system)

### End Dimension (`sable:the_end`)

A dimension physics file for The End with simple uniform values.

- **Gravity Y**: configurable (default -4.0)
- **Pressure**: 0.0 (vacuum)
- **Drag**: configurable (default 0.05)

## Configuration

| Setting | Default | Description |
|---|---|---|
| Overworld | enabled | Generate `sable:overworld` physics |
| The End | enabled | Generate `sable:the_end` physics |
| Gravity Y | -4.0 | Downward pull (more negative = stronger) |
| Pressure | 0.0 | Air pressure (End only) |
| Drag | 0.05 | Air resistance (End only) |
| Drag Terrain | 0.0 | Near-ground drag (Overworld only) |
| Drag Space | 0.0 | Space drag (Overworld only) |
| Datapack Priority | 1001 | Must be > 1000 to override Sable defaults |

## Real Y Projection

Sable sub-levels have their own local Y coordinate system. Endless Gravity uses `EndlessGravityAPI.getRealY(Entity)` to project sub-level coordinates to global Overworld Y, so atmosphere physics work correctly regardless of sub-level altitude.

The projection:
1. For non-Sable dimensions (Overworld, End, Nether): returns the entity's actual Y
2. For `sable:*` dimensions: reads Sable's `SubLevelAccess.getLogicalY()` to get global Y, falling back to `logicalPose().position().y()` + local Y offset

## Notes

- Datapacks are generated on first world load when Sable is present
- Changes to Sable config require a world reload or restart (`/reload` or `/datapack disable/enable`)
- Overworld atmosphere layers automatically affect Sable sub-levels in the Overworld dimension
