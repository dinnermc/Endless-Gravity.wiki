# Sable Integration

If [Sable](https://modrinth.com/mod/sable) is installed, Endless Gravity automatically detects it and provides additional configuration.

## How it works

Endless Gravity generates a Minecraft datapack with custom Sable physics values for The End dimension. This allows Sable's physics engine to apply gravity, pressure, and drag to entities in The End.

The datapack is generated at priority level 1001 (above Sable's built-in defaults of 1000) so it takes precedence.

## Configuration

| Setting | Default | Description |
|---|---|---|
| Gravity Y | -4.0 | More negative = stronger downward pull |
| Pressure | 0.0 | 0 = no pressure |
| Drag | 0.05 | Air resistance. 0 = no drag |
| Datapack Priority | 1001 | Must be > 1000 to override Sable defaults |

## Notes

- The datapack is created on first world load when Sable is present
- The Sable configuration section in the mod settings shows a **restart warning** — changes require a world reload or restart to take effect because Sable reads datapack values at world load
- Overworld layered gravity automatically affects Sable sub-levels in the Overworld dimension (no extra config needed)
