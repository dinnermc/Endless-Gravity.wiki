# Custom Dimensions

Any dimension can be opted into reduced gravity and/or an atmosphere through `config/endless_gravity/dimensions.json`. The file is the same on Fabric and NeoForge.

> The file is read once at startup. Restart the game after editing it. If an entry is missing any field, the whole file is treated as corrupt: it is backed up to `dimensions.json.bak` and the default is regenerated.

## Format

```json
{
  "dimensions": [
    {
      "dimension": "mymod:moon",
      "enableCustomGravity": true,
      "mobGravityOffset": 0.03,
      "enableAtmosphere": false,
      "atmosphereGravityMax": 0.0,
      "atmosphereBaseAltitude": 0.0,
      "atmosphereMaxAltitude": 0.0,
      "atmosphereMuffleGain": 0.0,
      "atmosphereMuffleGainHF": 0.0,
      "enableMobGravity": false,
      "mobGravityOffsetCustom": 0.0,
      "atmosphereLayers": []
    }
  ]
}
```

## Fields

| Field | Type | Meaning |
|---|---|---|
| `dimension` | string | Dimension id, e.g. `mymod:moon` |
| `enableCustomGravity` | boolean | Reduced gravity for players and mobs in this dimension |
| `mobGravityOffset` | double | Upward force per tick for **mobs** (players use `playerGravityOffset` from the config screen) |
| `enableAtmosphere` | boolean | Give the dimension its own atmosphere (linear ramp, below) |
| `atmosphereGravityMax` | double | Upward force per tick at the top of the atmosphere |
| `atmosphereBaseAltitude` | double | Y where the atmosphere starts (offset 0) |
| `atmosphereMaxAltitude` | double | Y at full vacuum (offset = `atmosphereGravityMax`) |

The remaining fields — `atmosphereMuffleGain`, `atmosphereMuffleGainHF`, `enableMobGravity`, `mobGravityOffsetCustom` and `atmosphereLayers` — are read from the file but are **not currently used** at runtime. They must still be present (see the corruption note above).

## Behaviour

- **Custom gravity** (`enableCustomGravity: true`) works like The End: **players** get `playerGravityOffset`, **mobs** get `mobGravityOffset`. Only players and mobs are affected — items, arrows, thrown projectiles and falling blocks are not.
- **Custom atmosphere** (`enableAtmosphere: true`) ramps **linearly** from `atmosphereBaseAltitude` (offset 0) to `atmosphereMaxAltitude` (offset `atmosphereGravityMax`) and applies to **all** entities. It is independent of the 8-layer pressure curve used for audio, Sable and Overworld gravity (see [[Atmosphere Layers]]).
- If neither flag is set for a dimension, it falls through to the built-in rules (Overworld atmosphere, or The End).
- The **Overworld** is special: it always uses the built-in 8-layer curve, so a `minecraft:overworld` entry's `enableAtmosphere` / `atmosphereBaseAltitude` / `atmosphereMaxAltitude` / `atmosphereGravityMax` are ignored (see below).

### Precedence

For players and mobs, the resolver stops at the first match:

1. Custom dimension gravity
2. Built-in Overworld atmosphere (layered curve), otherwise a custom dimension atmosphere
3. Built-in End gravity

Items, arrows, thrown projectiles and falling blocks only use steps 2 and 3.

## The Shipped Default

The default file contains an entry for both vanilla dimensions:

| Dimension | Custom gravity | Atmosphere |
|---|---|---|
| `minecraft:the_end` | on (`mobGravityOffset` 0.025) | off |
| `minecraft:overworld` | off | on (legacy entry — **ignored**, see below) |

The Overworld entry is a legacy leftover: **entity gravity in the Overworld always follows the 8-layer pressure curve** (same profile as atmospheric **audio** and the **Sable** datapack), so that entry's `atmosphereGravityMax` / `atmosphereBaseAltitude` / `atmosphereMaxAltitude` have no effect. Use the **Overworld** config tab (`Max Gravity Offset` and the eight layers) to tune it — see [[Atmosphere Layers]].

## Examples

### A low-gravity moon dimension

```json
{ "dimension": "mymod:moon", "enableCustomGravity": true, "mobGravityOffset": 0.03,
  "enableAtmosphere": false, "atmosphereGravityMax": 0.0, "atmosphereBaseAltitude": 0.0,
  "atmosphereMaxAltitude": 0.0, "atmosphereMuffleGain": 0.0, "atmosphereMuffleGainHF": 0.0,
  "enableMobGravity": false, "mobGravityOffsetCustom": 0.0, "atmosphereLayers": [] }
```

### A dimension with a thin upper atmosphere

```json
{ "dimension": "mymod:mars", "enableCustomGravity": false, "mobGravityOffset": 0.0,
  "enableAtmosphere": true, "atmosphereGravityMax": 0.05, "atmosphereBaseAltitude": 80.0,
  "atmosphereMaxAltitude": 600.0, "atmosphereMuffleGain": 0.2, "atmosphereMuffleGainHF": 0.1,
  "enableMobGravity": false, "mobGravityOffsetCustom": 0.0, "atmosphereLayers": [] }
```
