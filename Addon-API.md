# Addon API

Endless Gravity provides four events on `NeoForge.EVENT_BUS` and a public API class `EndlessGravityAPI`.

## Events

| Event | Cancellable | When | Use case |
|---|---|---|---|
| `GravityImmunityEvent` | Yes | Before the tag-based immunity check | Grant/deny temporary immunity per tick |
| `GravityApplicationEvent` | Yes | Before gravity is applied | Override offset or cancel entirely |
| `GravityAppliedEvent` | No | After gravity is applied | React to the applied offset |
| `FallDamageCalculationEvent` | Yes | When calculating velocity-based fall damage | Override damage multiplier/distance |

### GravityImmunityEvent

Fired before the `isGravityImmune()` check. Cancel to force-skip the immunity check, or use `setImmune()` to override the result.

```java
NeoForge.EVENT_BUS.addListener(GravityImmunityEvent.class, event -> {
    if (event.getEntity() instanceof Player && isKnockbacking) {
        event.setImmune(true);
    }
});
```

### GravityApplicationEvent

Fired before gravity offset is applied. Cancel to skip gravity entirely. Use `setOffset()` to change the strength.

```java
NeoForge.EVENT_BUS.addListener(GravityApplicationEvent.class, event -> {
    // Double the gravity offset
    event.setOffset(event.getOffset() * 2);
    // Or cancel for a specific entity
    if (event.getEntity().hasCustomName()) event.setCanceled(true);
});
```

Convenience getters: `getVelocity()` (delta movement) and `getPosition()`.

### GravityAppliedEvent (v1.0.8+)

Non-cancellable. Fired after `setDeltaMovement` applies the gravity offset. Useful for visual effects or logging.

```java
NeoForge.EVENT_BUS.addListener(GravityAppliedEvent.class, event -> {
    // React to gravity being applied
    double appliedOffset = event.getOffset();
    // spawn particles, play sounds, etc.
});
```

### FallDamageCalculationEvent

Fired when computing velocity-based fall damage. Cancel to prevent damage, or override damage multiplier and distance.

```java
NeoForge.EVENT_BUS.addListener(FallDamageCalculationEvent.class, event -> {
    event.setDamageMultiplier(0.5f);
});
```

## EndlessGravityAPI

```java
// Check immunity via tag
boolean immune = EndlessGravityAPI.isGravityImmune(entity);

// Config value access (read-only)
double playerOffset = EndlessGravityAPI.getPlayerGravityOffset();
double itemOffset = EndlessGravityAPI.getItemGravityOffset();
boolean playerEnabled = EndlessGravityAPI.isPlayerGravityEnabled();
int fallDamageMode = EndlessGravityAPI.getFallDamageMode();

// Overworld layer progress (0.0 to 1.0)
double progress = EndlessGravityAPI.getOverworldLayerProgress(level, y);
```

## Config Sync

All gameplay-affecting config values (`ConfigSyncPayload`) are automatically sent from the server to the client on player login via `PacketDistributor.sendToPlayer()`. No addon action needed.

- **Server side**: uses the server's config file
- **Client side**: overrides local config with server values on login
- **Client-only settings** (audio filter gain, muffling) remain local
