# Addon API

Endless Gravity exposes a small, stable API for other mods: read the gravity the mod would apply, and change or cancel it. The public surface is the `dinner.dev.endless_gravity.api` package — everything in it is versioned by `GravityApi.API_VERSION`, and nothing outside it (config, mixins, `EndlessGravityAPI`) is meant to be used by addons. The API is identical on Fabric and NeoForge.

> **Note:** The old cancellable events (`GravityImmunityEvent`, `GravityApplicationEvent`, `GravityAppliedEvent`, `FallDamageCalculationEvent`) were removed in 1.1.0. Use the API methods and the `gravity_immune` tag instead. The old `EndlessGravityAPI` utility class still works but is no longer the supported surface — see [[#Legacy / internal]].

---

## Depending on the API

Add the Modrinth Maven repository. Files resolve as `maven.modrinth:endless-gravity:<version>`:

```gradle
repositories {
    exclusiveContent {
        forRepository { maven { name = "Modrinth"; url = "https://api.modrinth.com/maven" } }
        filter { includeGroup "maven.modrinth" }
    }
}

dependencies {
    modImplementation "maven.modrinth:endless-gravity:1.3.0"                  // NeoForge
    // modImplementation "maven.modrinth:endless-gravity:1.3.0-1.21.1-fabric"  // Fabric
}
```

Declare the dependency in your metadata so the loader enforces a compatible version:

- **Fabric** — `depends` (`"endless_gravity": ">=1.3.0"`) in `fabric.mod.json`
- **NeoForge** — a `[[dependencies.mymod]]` entry with `versionRange = "[1.3.0,)"` in `neoforge.mods.toml`

---

## Querying Gravity

```java
import dinner.dev.endless_gravity.api.GravityApi;
import dinner.dev.endless_gravity.api.GravityContext;
import dinner.dev.endless_gravity.api.GravityChannel;
import dinner.dev.endless_gravity.api.GravitySource;

// Upward offset the mod would apply to this entity this tick (0.0 = vanilla gravity).
// Runs the exact same resolution (and modifiers) the mod itself uses.
double offset = GravityApi.getGravityOffset(entity);

// The full calculation: base source, offset after modifiers, cancellation.
GravityContext ctx = GravityApi.getGravityContext(entity); // null if the entity has no channel
if (ctx != null && ctx.applicable()) {
    double o = ctx.offset();
    GravitySource from = ctx.source(); // NONE, END, ATMOSPHERE, or CUSTOM_DIMENSION
}

// Which channel an entity maps to (or null): PLAYER, MOB, ITEM, ARROW, THROWN, BLOCK
GravityChannel channel = GravityApi.channelFor(entity);
```

`getGravityOffset` returns `0.0` while the mod leaves vanilla gravity alone (on the ground, in water, immune, or simply no offset), so it is safe to call unconditionally.

## Modifiers (the "calculate gravity" event)

`GravityApi.registerModifier` runs your code every time an offset is resolved for an entity. The modifier receives a mutable `GravityContext` and may change or cancel it:

```java
import dinner.dev.endless_gravity.api.GravityApi;
import net.minecraft.resources.ResourceLocation;

GravityApi.registerModifier(
        ResourceLocation.fromNamespaceAndPath("mymod", "low_gravity_zone"),
        100, // priority: higher runs first
        ctx -> {
            if (ctx.level().dimension().location().toString().equals("mymod:moon")) {
                ctx.addOffset(0.02);      // a little extra lift
            }
            if (ctx.entity().isUnderWater()) {
                ctx.cancel();             // leave vanilla gravity alone
            }
        });
```

- Modifiers run global-first in **descending priority**, then the entity's own modifier if one is set.
- `ctx.setOffset(v)` replaces the offset, `ctx.addOffset(v)` adds to it, `ctx.cancel()` skips this tick.
- `unregisterModifier(id)` removes a global modifier; re-registering the same id replaces it.
- Attach a one-off modifier to a single entity with `setEntityModifier(entity, modifier)` (it runs last); clear it with `clearEntityModifier(entity)` or by passing `null`.
- Keep modifiers cheap: they run for every candidate entity, every tick.

---

## Tags

### `endless_gravity:gravity_immune` (entity type tag)

Entities whose type is in this tag ignore reduced gravity. Add entries via datapack:

```json
{
  "replace": false,
  "values": [
    "mymod:my_floating_creature"
  ]
}
```

```java
boolean immune = GravityApi.isGravityImmune(entity);
```

---

## Atmosphere Queries

```java
// Pressure at a Y level: 1.0 at full atmosphere, 0.0 at vacuum
double pressure = GravityApi.getPressure(y);

// Atmosphere progress: 0.0 at full atmosphere, 1.0 at vacuum (progress = 1 - pressure)
double progress = GravityApi.getAtmosphereProgress(y);

// Upward gravity offset at a Y level (0 at full pressure, Max Gravity Offset at vacuum)
// Returns 0 when the atmosphere is disabled
double offset = GravityApi.getAtmosphereOffset(y);
```

`getPressure` / `getAtmosphereProgress` / `getAtmosphereOffset` read the configured 8-layer curve — the model driving audio, Sable and **Overworld entity gravity**. Another dimension with its own atmosphere entry ramps linearly instead, so use `getGravityOffset(entity)` for the value the mod actually applies to an entity.


## Constants

```java
int    apiVersion = GravityApi.API_VERSION; // 1
double base       = GravityApi.BASE;        // 64.0 — sea-level reference; atmosphere effects start above this
```

## Real Y Projection (Sable Sub-levels)

```java
// Project an entity out of a Sable sub-level into global Overworld Y.
// Returns entity.getY() unchanged when not in a sub-level (Fabric has no sub-levels).
double realY = GravityApi.getRealY(entity);
```

---

## Legacy / internal

`EndlessGravityAPI` (`dinner.dev.endless_gravity.EndlessGravityAPI`) is the old utility class. Its atmosphere helpers now have `GravityApi` equivalents (`getPressure`, `getAtmosphereProgress`, `getAtmosphereOffset`, `getRealY`, `isGravityImmune`). The Sable-specific helpers (`isSableLoaded`, `isSableManaged`, `isOverworldOrSable`) and `getAtmosphereMuffleGain` / `getAtmosphereMuffleGainHF` remain only there; they are internal and may change without notice.

## Config Sync

All gameplay-affecting config values are synced from server to client on login via `ConfigSyncPayload`.

- **Server side**: uses the server's config file
- **Client side**: overrides local config with server values on login
- **Client-only** settings (audio filter gains) remain local

Addons can read `Config.COMMON` directly (fields are `ConfigValue<?>`) — gameplay values always reflect the server-synced ones after login. `Config` itself is internal.
