# Troubleshooting

### The End gravity does nothing

Check the **The End** tab: *Enable Entity Gravity* (and per-entity toggles) may be off. Remember the default offsets (0.025–0.055) are *smaller* than vanilla gravity (≈0.08/tick), so you feel reduced gravity, not weightlessness — fly higher and you still drift down slowly.

### The Overworld still feels normal

Overworld gravity only eases off well above the ground. The default atmosphere starts at **Y 64** and reaches full strength around **Y 3500**, so at normal build heights the effect is small. Jump off a high platform or fly up to feel it. Also confirm **Overworld → Enable Atmosphere** and **Entity Gravity** are on.

### I changed "Max Gravity Offset" and the Overworld didn't change

`Max Gravity Offset` is the peak of the **layered** curve (`offset = progress × max`) and *does* apply to the Overworld. If nothing changes, make sure **Overworld → Enable Atmosphere** and **Entity Gravity** are on, and that you are above **Y 64** (progress is 0 at sea level). Note the shipped `config/endless_gravity/dimensions.json` still contains a `minecraft:overworld` entry, but its linear ramp is **ignored** by the Overworld. See [[Atmosphere Layers]] and [[Custom Dimensions]].

### No config screen

- **Fabric** — install [Mod Menu](https://modrinth.com/mod/modmenu) and [Cloth Config](https://modrinth.com/mod/cloth-config); the button appears in Mod Menu.
- **NeoForge** — open *Mods → Endless Gravity → Config* (Cloth Config is bundled). If the button is missing, Cloth Config may have failed to load.

### My custom dimension does nothing

- The id must match the dimension exactly (e.g. `mymod:moon`), including namespace.
- Every field must be present, or the file is regenerated from the default (a `.bak` is kept).
- The file is read **once at startup** — restart after editing.
- On Fabric, custom-dimension gravity applies to **mobs only** (players are NeoForge-only).

### Gravity stack / falls oddly after a dimension change

Velocity is intentionally frozen while the game is paused, but fast dimension transitions can carry residual velocity. Lower the relevant offset if it becomes noticeable.

### Config changes don't reach players on a server

Gameplay settings are synced from the server to clients on login. Change them **server-side**; a client's own config for synced values is ignored, and client-only settings (audio, particles, custom dimensions) always come from each client's local config.

### Conflicts with Create: Cosmonautics

On NeoForge, when Cosmonautics is installed Endless Gravity **backs off Overworld gravity** and lets Cosmonautics own it. The End is unaffected.

### Sable physics don't match

Sable reads its datapacks at world load; in-game changes need a restart or `/reload`. Datapack files live in `config/endless_gravity_datapack`.

### Still stuck?

Open an issue on [GitHub](https://github.com/dinnermc/Endless-Gravity/issues) with your loader, the mod list, and the relevant config.
