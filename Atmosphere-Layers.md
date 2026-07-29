# Atmosphere Layers

When `Atmosphere Enabled` is on, the Overworld (and Sable Overworld sub-levels) use a realistic layered atmosphere system. Each property is interpolated linearly between layer boundaries.

## Layer Boundaries

| Layer | Y | Description |
|---|---|---|
| **Base** | 64 | Sea level. Atmosphere begins here |
| **Tropopause** | 400 | End of troposphere |
| **Stratopause** | 900 | End of stratosphere; coldest point at night |
| **Mesopause** | 1200 | Mesosphere ends |
| **Kármán Line** | 1800 | Conventional edge of space |
| **Space** | 2500 | Deep space begins |
| **Deep Space** | 3500 | Maximum effect plateau |

## Gravity

At Y=64 (Base) the gravity offset is 0 (vanilla gravity). As you ascend, a configurable upward force is added linearly up to `Gravity Max` (default 0.07) at Y=3500 (Deep Space).

```
offset(y) = atmosphereProgress(y) × configGravityMax
```

This means at Y=1800 (Kármán Line) you get roughly half the maximum offset, and at Y=3500 you get full zero-gravity lift.

## Drag (Inertia)

Minecraft applies air drag every tick, multiplying velocity by ~0.91 (horizontal) and ~0.98 (vertical). This causes entities to slow down even in empty space.

Endless Gravity compensates by dividing velocity by the same factor **after** each tick, producing true Newtonian inertia. The compensation ramps linearly from 0% at Y=64 to 100% at Y=1800 (Kármán Line).

Above the Kármán Line there is **zero drag** — entities maintain their velocity indefinitely.

## Muffling

The low-pass audio filter interpolates from clear (gain=1.0, gainHF=1.0) at Y=64 to fully muffled at Y=3500 using config values:

- `Muffle Gain` (default 0.1) — overall volume of the filter
- `Muffle Gain HF` (default 0.05) — high-frequency attenuation

## Temperature

When `Temperature Enabled` is on, the player takes freezing damage above the stratopause. Temperature progress follows a peak curve:

- Y=64 to Y=900: temperature drops linearly (freezing increases)
- Y=900 to Y=3500: temperature stays at maximum cold

## Oxygen

When `Oxygen Enabled` is on, the player takes suffocation damage when oxygen is depleted. Oxygen progress:

- Y=64: 100% oxygen
- Y=64 to Y=1800: oxygen decreases linearly
- Y=1800+ (Kármán Line): **vacuum** — no oxygen

The player's air supply depletes, dealing suffocation damage. Armor or potions do not protect against this.

## Real Y Projection (Sable Sub-levels)

Sable sub-levels exist at their own local Y coordinates. Endless Gravity uses Sable's API to project sub-level coordinates to the global Overworld Y, so atmosphere physics work correctly in Sable sub-levels at any altitude.
