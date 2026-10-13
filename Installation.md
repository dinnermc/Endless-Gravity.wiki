# Installation

Endless Gravity ships as **two builds** for Minecraft 1.21.1 — one for NeoForge and one for Fabric. Pick the one that matches your loader; they share the same config format and behaviour.

## Download

Get the mod from [Modrinth](https://modrinth.com/mod/endless-gravity) or [GitHub Releases](https://github.com/dinnermc/Endless-Gravity/releases).

| Build | File | Loader |
|---|---|---|
| NeoForge | `endless_gravity-1.3.0.jar` | NeoForge 21.1+ |
| Fabric | `endless_gravity-fabric-1.3.0-1.21.1-fabric.jar` | Fabric Loader 0.16+ |

The Fabric build also needs **[Fabric API](https://modrinth.com/mod/fabric-api)**.

> Because both files can share the same version number, always double-check you grabbed the one for your loader (`-fabric` in the name).

## Requirements

- **Minecraft 1.21.1**
- **Java 21**
- **NeoForge 21.1+** or **Fabric Loader 0.16+**
- **Fabric API** (Fabric build only)

### Optional

- **Cloth Config** — bundled (Jar-in-Jar) on NeoForge; install it on Fabric to get the config screen
- **Mod Menu** (Fabric) — adds a button to reach the config screen
- **Sable** (NeoForge only) — full physics-engine integration; the mod runs fine without it (see [[Sable Integration]])
- **Create: Cosmonautics** (NeoForge only) — when present, Endless Gravity backs off Overworld gravity and lets Cosmonautics own it

## Installing

1. Install the loader for 1.21.1 (NeoForge or Fabric).
2. Drop the matching jar (and Fabric API, for Fabric) into your `mods/` folder.
3. Launch the game.

The mod works **server-side** too: install it on the server and clients get the synced gameplay config automatically. Client-only settings (audio filters, particle gravity, custom dimensions) always come from the local config.

## File Locations

| File | Location | Notes |
|---|---|---|
| Config (NeoForge) | `config/endless_gravity-common.toml` | Written by NeoForge |
| Config (Fabric) | `config/endless_gravity.json` | Written by the mod |
| Custom dimensions | `config/endless_gravity/dimensions.json` | Both loaders, see [[Custom Dimensions]] |
| Sable datapack | `config/endless_gravity_datapack` | NeoForge + Sable only |

## Updating

Replace the jar with the new version. Config files are preserved across updates; new options fall back to their defaults, and removed ones are ignored.
