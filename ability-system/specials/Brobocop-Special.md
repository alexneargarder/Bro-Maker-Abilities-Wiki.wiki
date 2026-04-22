- **Source bro:** Brobocop
- **Preset for JSON:** `"Brobocop"`

## JSON

Minimum configuration, all defaults:

```json
{
  "special": {
    "preset": "Brobocop"
  }
}
```

With overrides:

```json
{
  "special": {
    "preset": "Brobocop",
    "targetingDuration": 3.0,
    "missileSpeed": 500,
    "scanningRange": 15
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
| `missileSpeed` | float | 400 | Launch speed of each guided Auto 9 shot. |
| `missileFireInterval` | float | 0.12 | Delay in seconds between firing successive missiles at locked targets. |
| `targetingGunColumn` | int | 3 | Gun sprite column shown while firing missiles. |

## Animation defaults

This preset sets `instantUse = true` in its constructor. No animation fields are overridden.

| Field | Default |
|-------|---------|
| `instantUse` | true |
