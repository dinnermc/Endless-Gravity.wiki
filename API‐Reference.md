# API Reference

Endless Gravity exposes an API for other mods to interact with gravity mechanics.

## Adding as a Dependency

Add Endless Gravity as a `compileOnly` dependency in your `build.gradle`:

```groovy
repositories {
    maven {
        url = "https://api.modrinth.com/maven"
    }
}

dependencies {
    compileOnly "maven.modrinth:endless-gravity:1.0.2:neoforge-1.21.1"
}
```

## EndlessGravityAPI

Static utility class with config getters and tag access.

```java
import dinner.dev.endless_gravity.EndlessGravityAPI;

// Check if gravity is active in the current dimension
boolean active = EndlessGravityAPI.isGravityEnabled(level);

// Check if an entity is gravity immune
boolean immune = EndlessGravityAPI.isGravityImmune(entity);

// Read config values
double playerOffset = EndlessGravityAPI.getPlayerGravityOffset();
boolean playerEnabled = EndlessGravityAPI.isPlayerGravityEnabled();
int damageMode = EndlessGravityAPI.getFallDamageMode();
```

## Events

### GravityApplicationEvent

Fired before gravity is applied to an entity in The End.

| Field | Description |
|---|---|
| `getEntity()` | The entity about to have gravity applied |
| `getOffset()` | Current gravity offset from config |
| `setOffset(double)` | Set a custom offset (0 = no gravity) |

Cancel the event to prevent gravity entirely.

```java
@SubscribeEvent
public void onGravity(GravityApplicationEvent event) {
    // Cancel gravity for entities with levitation enchantment
    if (event.getEntity() instanceof Player player) {
        if (hasLevitation(player)) {
            event.setCanceled(true);
        }
    }
}

@SubscribeEvent
public void amplifyGravity(GravityApplicationEvent event) {
    // Double the gravity effect
    event.setOffset(event.getOffset() * 2.0);
}
```

### FallDamageCalculationEvent

Fired when velocity-based fall damage is calculated (mode 2 only).

| Field | Description |
|---|---|
| `getPlayer()` | The player taking damage |
| `getDamageMultiplier()` | Current damage multiplier (default 1.0) |
| `setDamageMultiplier(float)` | Modify the multiplier |
| `getDistance()` | Calculated fall distance |
| `setDistance(float)` | Modify the distance |

Cancel the event to prevent fall damage entirely.

```java
@SubscribeEvent
public void onFallDamage(FallDamageCalculationEvent event) {
    // Reduce damage by 50% for players with feather falling
    if (hasFeatherFalling(event.getPlayer())) {
        event.setDamageMultiplier(0.5F);
    }
}
```

## Entity Tags

### gravity_immune

Entities in this tag skip gravity in The End entirely.

Add entries via datapack:

```json
{
  "replace": false,
  "values": [
    "mymod:my_entity"
  ]
}
```

Or in code:

```java
// Check if an entity type is gravity immune
boolean immune = entity.getType().is(EndlessGravityAPI.GRAVITY_IMMUNE);
```
