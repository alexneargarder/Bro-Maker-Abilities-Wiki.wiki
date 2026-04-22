- **Source bro:** Burt Brommer
- **Preset for JSON:** `"BurtBrommer"`

## JSON

Minimum configuration, all defaults:

```json
{
  "special": {
    "preset": "BurtBrommer"
  }
}
```

With overrides:

```json
{
  "special": {
    "preset": "BurtBrommer",
    "targetingDuration": 3.0,
    "remoteProjectileSpeed": 1000,
    "recoilForce": 150
  }
}
```

## Fields

[[All common ability options|Common-Ability-Options]] are supported. Fields unique to this preset:

| Field | Type | Default | Purpose |
|-------|------|---------|---------|
| `targetingDuration` | float | 5 | How long the targeting cursor stays active before auto-firing. |
| `scanningRange` | float | 10 | Radius used when scanning for the next target to lock onto. |
| `specialCooldownDelay` | float | 0.13 | Minimum time between successive special uses. |
| `remoteProjectileSpeed` | float | 800 |  |
| `recoilForce` | float | 110 | Horizontal impulse applied backward on the bro when the shot fires. |
| `special2Sounds` | string[] | sourced from bro | Sound played when the targeting system activates. |
| `special3Sounds` | string[] | sourced from bro | Heartbeat sound looped during targeting. |
| `special4Sounds` | string[] | sourced from bro | Sound played when the shot fires. |

## Animation defaults

| Field | Default |
|-------|---------|
| `animationRow` | 10 |
