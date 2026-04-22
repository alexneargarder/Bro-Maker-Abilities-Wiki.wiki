- **Source bro:** Indiana Brones
- **Preset for JSON:** `"IndianaBrones"`

## JSON

Minimum configuration, all defaults:

```json
{
  "special": {
    "preset": "IndianaBrones"
  }
}
```

With overrides:

```json
{
  "special": {
    "preset": "IndianaBrones",
    "fireSpeedX": 1000,
    "recoilY": 80,
    "shakeAmount": 0.6
  }
}
```

## Fields

[[All common ability options|Common-Ability-Options]] are supported. Fields unique to this preset:

| Field | Type | Default | Purpose |
|-------|------|---------|---------|
| `projectileName` | string | `"IndianaBrones"` | Name of the projectile prefab fired during the special. |
| `fireSpeedX` | float | 800 | Horizontal speed of the fired projectile. |
| `fireSpeedYVariance` | float | 10 | Maximum random vertical speed variance applied to each shot. |
| `recoilY` | float | 50 | Vertical recoil applied to the bro on firing. |
| `recoilX` | float | 50 | Horizontal recoil applied to the bro on firing. |
| `shakeAmount` | float | 0.4 | Camera shake magnitude on firing. |

## Animation defaults

| Field | Default |
|-------|---------|
| `spawnOffsetX` | 14 |
| `spawnOffsetY` | 9 |
