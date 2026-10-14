# Atmosphere Layers

The Overworld's atmosphere is described by a single configurable **pressure curve** made of 8 `altitude:pressure` pairs. The curve is the backbone of atmospheric **audio**, the **Sable** datapack, the read-only API, and **Overworld entity gravity**.

## Pressure

Pressure is defined by 8 configurable `altitude:pressure` pairs. `1.0` is full atmosphere, `0.0` is vacuum. Between points the curve is interpolated **linearly**; above the last point it stays at `0.0`.

**Default curve:**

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

**Progress** is the inverse of pressure, clamped to `0..1`:

```
progress(y) = clamp(1 - pressure(y), 0, 1)
```

So progress is 0 at full atmosphere and 1 in vacuum.

## Where the Curve Is Used

| System | Uses the 8-layer curve? |
|---|---|
| Atmospheric **audio** muffling | Yes — interpolated from the curve via progress |
| **Sable** Overworld datapack | Yes — every layer becomes a pressure-function entry |
| API reads (`getPressure`, `getAtmosphereProgress`, `getAtmosphereOffset`) | Yes |
| **Entity gravity** in the Overworld | Yes — always interpolated from the 8-layer curve |

## Entity Gravity vs. the Curve

Entity gravity for an atmosphere is resolved **per dimension**:

- In the **Overworld**, gravity always follows the 8-layer curve: `offset(y) = progress(y) × atmosphereGravityMax`. This is the same curve that drives audio and the Sable datapack, so gravity stays in step with them.
- Other dimensions may define their **own** atmosphere entry with `enableAtmosphere: true`; those ramp **linearly** between `atmosphereBaseAltitude` and `atmosphereMaxAltitude` (see [[Custom Dimensions]]).

> The shipped `dimensions.json` still contains a legacy `minecraft:overworld` entry, but its linear ramp is **ignored**: the Overworld always uses the layered curve. Audio, Sable and entity gravity therefore share the exact same profile.

## Derived Systems

### Gravity (layered curve)

```
offset(y) = progress(y) × Max Gravity Offset   (default 0.075)
```

At Y 64 the offset is 0 (vanilla gravity); higher up it grows toward the full upward force. The default peak stays below vanilla downward gravity (0.08/tick), so a small residual pull always remains instead of perfect zero-G. The `Entity Gravity` toggle controls whether this applies to entities.

### Muffling

The low-pass audio filter interpolates from clear (gain 1.0) at full pressure to the configured values in vacuum:

```
muffleGain(y)   = 1 - progress(y) × (1 - Muffle Gain)      (default Muffle Gain 0.01)
muffleGainHF(y) = 1 - progress(y) × (1 - Muffle Gain HF)   (default Muffle Gain HF 0.005)
```

`Muffle Gain` and `Muffle Gain HF` live on the **Overworld** config tab; the filter applies in the Overworld (and, on NeoForge, Sable sub-levels) and in The End.

## Real Y Projection (Sable Sub-levels)

Sable sub-levels use their own local Y coordinates. Endless Gravity projects sub-level coordinates to the global Overworld Y (`GravityApi.getRealY`) so the pressure curve applies correctly inside sub-levels at any altitude. On Fabric (no Sable) this returns the entity's own Y.
