# Atmosphere Layers

The Overworld's atmosphere is described by a single configurable **pressure curve** made of 8 `altitude:pressure` pairs. The curve is the backbone of atmospheric **audio**, the **Sable** datapack, and the read-only API — and it is also used for entity gravity whenever a dimension does not define its own atmosphere.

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
| **Entity gravity** in the Overworld | Only when the dimension has no custom atmosphere entry (see below) |

## Entity Gravity vs. the Curve

Entity gravity for an atmosphere is resolved **per dimension**:

- If the dimension has a custom entry with `enableAtmosphere: true`, gravity ramps **linearly** between that entry's `atmosphereBaseAltitude` and `atmosphereMaxAltitude` (see [[Custom Dimensions]]).
- Otherwise — only when no such entry exists — the mod falls back to the layered curve: `offset(y) = progress(y) × atmosphereGravityMax`.

The shipped `dimensions.json` gives the Overworld an atmosphere entry (base 64, max 3500, peak 0.075), so **in a default install Overworld entity gravity follows that linear ramp**, while audio and Sable keep using the 8-layer curve. The two agree at the endpoints (Y 64 and Y 3500) but differ in between.

> This is intentional: the 8-layer curve is the atmospheric *profile* that shapes sound and Sable, while entity gravity uses the per-dimension ramp so it stays independent and easy to tune. The two are not meant to be identical.

## Derived Systems

### Gravity (layered fallback)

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
