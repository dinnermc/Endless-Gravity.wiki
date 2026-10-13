# Addon Development

Guide for mods that extend Endless Gravity's mechanics. The supported surface is the `dinner.dev.endless_gravity.api` package (`GravityApi`) plus datapack tags. It works the same on Fabric and NeoForge — use the loader's own entrypoint to register modifiers.

## Use Cases

- **Enchantments** that reduce, cancel, or amplify gravity
- **Armor** that makes the wearer immune to gravity
- **Items** that interact with low-gravity physics
- **Custom entities** that float or behave differently in The End
- **Custom dimensions** that reuse the atmosphere pressure curve

## Depending on the API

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

Add `endless_gravity` to your dependencies (`depends` in `fabric.mod.json`, or a `[[dependencies.mymod]]` entry in `neoforge.mods.toml`) so the loader enforces a compatible version.

## Examples

### Change gravity for your own rules (modifier)

The main hook is `GravityApi.registerModifier(...)` — the "calculate gravity" event. It runs whenever the mod resolves an offset for an entity. Register it once, at mod init or server start.

Armor that cancels gravity while worn:

```java
GravityApi.registerModifier(
        ResourceLocation.fromNamespaceAndPath("mymod", "feather_boots"),
        0,
        ctx -> {
            if (ctx.channel() == GravityChannel.PLAYER
                    && ctx.entity() instanceof LivingEntity living
                    && living.getItemBySlot(EquipmentSlot.FEET).is(MyItems.FEATHER_BOOTS)) {
                ctx.cancel(); // leave vanilla gravity alone
            }
        });
```

A custom dimension that adds its own lift:

```java
GravityApi.registerModifier(
        ResourceLocation.fromNamespaceAndPath("mymod", "moon"),
        0,
        ctx -> {
            if (ctx.level().dimension().location().toString().equals("mymod:moon")) {
                ctx.addOffset(0.03);
            }
        });
```

See [[Addon API]] for the full modifier contract (priority order, per-entity modifiers, `setOffset`/`addOffset`/`cancel`).

### Read the gravity the mod would apply

```java
double offset = GravityApi.getGravityOffset(entity); // 0.0 if vanilla gravity is left alone
```

### Gravity Immune Entity (datapack)

Make a custom entity ignore reduced gravity via a datapack tag — create `data/mymod/tags/entity_type/gravity_immune.json` (with `endless_gravity` as a dependency):

```json
{
  "replace": false,
  "values": [
    "mymod:my_floating_creature"
  ]
}
```

Or check the tag at runtime:

```java
boolean immune = GravityApi.isGravityImmune(entity);
```

### Read Atmosphere State

React to the pressure curve for your own mechanics (e.g., a magic spell that strengthens with altitude):

```java
double progress = GravityApi.getAtmosphereProgress(player.getY());
if (progress > 0.5) {
    // in the upper atmosphere — boost your effect
}
```

### Reuse the Real Y Projection

If your mod works inside Sable sub-levels, project coordinates to global space:

```java
double globalY = GravityApi.getRealY(entity);
```

### Read Synced Config Values

Read the effective (server-synced) config values from `Config.COMMON` (internal):

```java
import dinner.dev.endless_gravity.Config;

double maxGravity = Config.COMMON.atmosphereGravityMax.get();
double endOffset  = Config.COMMON.playerGravityOffset.get();
```

## Tips

- `GravityApi` query methods are cheap and safe to call on any thread; they never touch the config screen
- Modifiers run for every candidate entity, every tick — keep them cheap and side-effect free
- Register modifiers once. Re-registering the same id replaces the previous modifier; `unregisterModifier(id)` removes it
- Add `endless_gravity` to your loader metadata if you compile against the API
- The `gravity_immune` tag is an entity **type** tag — immunity is per entity type, not per instance
