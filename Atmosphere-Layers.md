# Atmosphere Layers

The Overworld (and Sable sub-levels) use a single configurable **pressure curve** instead of hardcoded layer constants. Every atmosphere system — gravity, muffling, temperature, oxygen, and the Sable datapack — derives from the same curve.

## Pressure

Pressure is defined by 8 configurable `altitude:pressure` pairs (see [[Configuration]]). Pressure 1.0 means full atmosphere, 0.0 means vacuum. Between points the curve is interpolated linearly; above the last point it stays at 0.0.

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

**Progress** is the inverse of pressure, normalized so it ramps from 0.0 (full atmosphere at the base, Y=64) to 1.0 (vacuum):

```
progress(y) = 1 - pressure(y)   (clamped to 0..1)
```

## Derived Systems

All systems use `progress(y)` as their single input:

### Gravity

```
offset(y) = progress(y) × Max Gravity Offset (default 0.075)
```

At Y=64 the offset is 0 (vanilla gravity); at Y=3500 you get the full upward force. The default keeps a small residual pull (below the vanilla 0.08 per-tick gravity) so motion still slows instead of drifting at perfect zero-G. The `Entity Gravity` toggle controls whether this applies to entities; the offset is also exposed to addons and Sable.

### Muffling

The low-pass audio filter interpolates from clear (gain=1.0, gainHF=1.0) at full pressure to the configured values at vacuum:

```
muffleGain(y)  = 1 - progress(y) × (1 - Muffle Gain)       (default Muffle Gain 0.01)
muffleGainHF(y) = 1 - progress(y) × (1 - Muffle Gain HF)   (default Muffle Gain HF 0.005)
```

### Temperature

When `Enable Temperature` is on, the player accumulates freeze (ice overlay) as pressure drops. Freezing only starts above atmosphere progress ≥ 0.5 (roughly Y 400+ with the default curve, same threshold as suffocation) and is remapped so it begins at 0 exactly there, ramping to max at deep space — the troposphere stays frost-free.

```
freezeProgress(y) = (progress(y) - 0.5) / 0.5   (only when progress ≥ 0.5, 0 otherwise)
```

Freeze damage is applied every `Freeze Interval` ticks (default 20), scaling with altitude **and** time spent exposed — the longer a player lingers in the cold, the harder each burst hits. Only the Stellar Suit stops it.

In **The End** the same effects apply at constant full intensity at every altitude (the dimension has no pressure curve — it is always vacuum).

### Oxygen

When `Enable Oxygen` is on, players in genuinely thin air (atmosphere progress ≥ 0.5, roughly Y 400+ with the default curve) take suffocation damage unless wearing the Stellar Helmet + Chestplate. The threshold keeps the troposphere breathable so elevated respawn points never cause a death loop.

```
oxygenProgress(y) = progress(y)
```

The Stellar chestplate tank drains at `Oxygen Rate` units per second while breathing thin air, and recharges at `Recharge Rate` per second at full pressure. Without the suit, thin air applies a gradual suffocation overlay (`Suffocation Fade Ticks`) and then drowning damage.

## The End

The End has no atmosphere curve: it is a **full vacuum at every altitude**. Both `Enable Temperature` and `Enable Oxygen` apply there at constant maximum intensity — freezing and suffocation work anywhere in the dimension regardless of Y. The Stellar Suit still protects (helmet + chestplate for breathing), but the tank can never recharge inside The End since there is no atmospheric pressure to pull oxygen from.

## Real Y Projection (Sable Sub-levels)

Sable sub-levels use their own local Y coordinates. Endless Gravity projects sub-level coordinates to the global Overworld Y (`EndlessGravityAPI.getRealY`) so the pressure curve applies correctly inside Sable sub-levels at any altitude.
