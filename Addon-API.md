# Addon API

Endless Gravity provides events on `NeoForge.EVENT_BUS` and a public API class `EndlessGravityAPI`.

---

## Events

All events are in the `dinner.dev.endless_gravity.event` package.

| Event | Cancellable | When | Use case |
|---|---|---|---|
| `GravityImmunityEvent` | Yes | Before tag-based immunity check | Grant/deny per-tick immunity |
| `GravityApplicationEvent` | Yes | Before gravity offset is applied | Override offset or cancel entirely |
| `GravityAppliedEvent` | No | After gravity is applied | React to the applied offset |
| `FallDamageCalculationEvent` | Yes | During velocity-based fall damage | Override damage multiplier/distance |

### GravityImmunityEvent

Fired before `isGravityImmune()`. Cancel to force-skip the check, or `setImmune()` to override.

```java
NeoForge.EVENT_BUS.addListener(GravityImmunityEvent.class, event -> {
    if (event.getEntity() instanceof Player player && player.isShiftKeyDown()) {
        event.setImmune(true);
    }
});
```

### GravityApplicationEvent

Fired before gravity is applied. Cancel to skip entirely. Use `setOffset()` to change strength.

```java
NeoForge.EVENT_BUS.addListener(GravityApplicationEvent.class, event -> {
    event.setOffset(event.getOffset() * 2);
    // or cancel entirely:
    if (event.getEntity().hasCustomName()) event.setCanceled(true);
});
```

Convenience getters: `getVelocity()` (entity delta movement), `getPosition()`.

### GravityAppliedEvent

Non-cancellable. Fired after `setDeltaMovement` applies the gravity offset.

```java
NeoForge.EVENT_BUS.addListener(GravityAppliedEvent.class, event -> {
    spawnParticles(event.getEntity());
});
```

### FallDamageCalculationEvent

Fired when computing velocity-based fall damage in Velocity-Based mode.

```java
NeoForge.EVENT_BUS.addListener(FallDamageCalculationEvent.class, event -> {
    event.setDamageMultiplier(0.5f);
});
```

---

## EndlessGravityAPI

Full class: `dinner.dev.endless_gravity.EndlessGravityAPI`

### Dimension checks

```java
// Is this entity's dimension affected by End/Sable low gravity?
boolean inEndOrSable = EndlessGravityAPI.isEndOrSable(entity);

// Is this the Overworld or a Sable sub-level with atmosphere
boolean isOverworldOrSable = EndlessGravityAPI.isOverworldOrSable(level);
```

### Gravity immunity

```java
boolean immune = EndlessGravityAPI.isGravityImmune(entity);
```
Checks the `endless_gravity:gravity_immune` entity type tag.

### Layer constants

```java
int BASE = EndlessGravityAPI.BASE;           // 64
int TROPOPAUSE = EndlessGravityAPI.TROPOPAUSE; // 400
int STRATOPAUSE = EndlessGravityAPI.STRATOPAUSE; // 900
int MESOPAUSE = EndlessGravityAPI.MESOPAUSE;   // 1200
int KARMAN_LINE = EndlessGravityAPI.KARMAN_LINE; // 1800
int SPACE = EndlessGravityAPI.SPACE;         // 2500
int SPACE_DEEP = EndlessGravityAPI.SPACE_DEEP; // 3500
```

### Atmosphere queries

```java
// Get the entity's real Y, handling Sable sub-level projection
double realY = EndlessGravityAPI.getRealY(entity);

// Atmosphere progress 0→1 from BASE to SPACE_DEEP (Y=64 to 3500)
double progress = EndlessGravityAPI.getAtmosphereProgress(y);

// Vertical gravity offset at a given Y (0 at BASE, config max at SPACE_DEEP)
double offset = EndlessGravityAPI.getAtmosphereOffset(y);

// Drag compensation factor (1.0 = vanilla, up to 1/0.91 at space)
double drag = EndlessGravityAPI.getAtmosphereDrag(y);

// Muffle gains at a given Y
double muffleGain = EndlessGravityAPI.getAtmosphereMuffleGain(y);
double muffleGainHF = EndlessGravityAPI.getAtmosphereMuffleGainHF(y);

// Temperature progress 0→1 from BASE to STRATOPAUSE (peaks cold at 900)
double temp = EndlessGravityAPI.getTemperatureProgress(y);

// Oxygen progress 0→1 from BASE to KARMAN_LINE (vacuum at 1800)
double oxygen = EndlessGravityAPI.getOxygenProgress(y);
```

### Config access

```java
double playerOffset = EndlessGravityAPI.getPlayerGravityOffset();
double itemOffset = EndlessGravityAPI.getItemGravityOffset();
double arrowOffset = EndlessGravityAPI.getArrowGravityOffset();
double thrownOffset = EndlessGravityAPI.getThrownGravityOffset();
double blockOffset = EndlessGravityAPI.getBlockGravityOffset();
double particleMultiplier = EndlessGravityAPI.getParticleMultiplier();

boolean playerEnabled = EndlessGravityAPI.isPlayerGravityEnabled();
boolean itemEnabled = EndlessGravityAPI.isItemGravityEnabled();
boolean arrowEnabled = EndlessGravityAPI.isArrowGravityEnabled();
boolean thrownEnabled = EndlessGravityAPI.isThrownGravityEnabled();
boolean blockEnabled = EndlessGravityAPI.isBlockGravityEnabled();

int fallDamageMode = EndlessGravityAPI.getFallDamageMode();
double fallDamageMinVelocity = EndlessGravityAPI.getFallDamageMinVelocity();
double fallDamageVelocityScale = EndlessGravityAPI.getFallDamageVelocityScale();
```

### Sable sub-level helper

```java
// For a Sable sub-level entity, get the origin Y of that sub-level.
// Returns the entity's current Y if not in a Sable dimension.
double originY = EndlessGravityAPI.getSubLevelOriginY(entity);
```

---

## Config Sync

All gameplay-affecting config values are automatically synced from server to client on login via `ConfigSyncPayload`.

- **Server side**: uses the server's config file
- **Client side**: overrides local config with server values on login
- **Client-only** settings (audio filter gains) remain local

Addons can read `Config.COMMON` directly (fields are `ConfigValue<?>`) or use the `EndlessGravityAPI` convenience getters which always return the effective (server-synced) value.
