# Loader Differences

Endless Gravity has a **Fabric** build and a **NeoForge** build for Minecraft 1.21.1. They share the same config format, the same addon API and the same gameplay for The End and the Overworld. These are the only known differences.

| Feature | NeoForge | Fabric |
|---|---|---|
| Config screen | Mod list → Endless Gravity → Config | Mod Menu → Endless Gravity → Config (needs Mod Menu + Cloth Config) |
| Config file | `config/endless_gravity-common.toml` | `config/endless_gravity.json` |
| **Sable** integration | Supported (sub-level physics + generated datapacks) | Not supported |
| **Create: Cosmonautics** | When installed, Endless Gravity backs off Overworld gravity and lets Cosmonautics own it | Not supported |
| Custom dimensions — players | Reduced gravity applied | Not applied (mobs only) |
| Custom dimensions — mobs | Reduced gravity applied | Reduced gravity applied |
| Real Y projection | Projects out of Sable sub-levels | No sub-levels; returns the entity's own Y |
| Mobs in The End | Handled by the entity-tick handler | Handled by a `LivingEntity` mixin |
| Mobs in custom dimensions | Reduced gravity applied | Reduced gravity applied |

Everything else — The End offsets, the Overworld atmosphere (audio, Sable aside), fall damage, particles, config sync and the [[Addon API]] — behaves identically on both loaders.

See also:

- [[Installation]] for the right download and requirements per loader
- [[Sable Integration]] (NeoForge only)
- [[Configuration]] for the full option list
