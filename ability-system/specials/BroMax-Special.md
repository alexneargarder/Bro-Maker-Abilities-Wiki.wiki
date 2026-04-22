- **Source bro:** Bro Max
- **Preset for JSON:** `"BroMax"`

## JSON

Minimum configuration, all defaults:

```json
{
  "special": {
    "preset": "BroMax"
  }
}
```

With overrides:

```json
{
  "special": {
    "preset": "BroMax",
    "boomerangSpeed": 300,
    "boomerangSpeedY": 20,
    "catchFrameRate": 0.035
  }
}
```

## Fields

[[All common ability options|Common-Ability-Options]] are supported. Fields unique to this preset:

| Field | Type | Default | Purpose |
|-------|------|---------|---------|
| `boomerangName` | string | `"Boomerang"` | Name of the boomerang projectile prefab to load. |
| `boomerangSpeed` | float | 240 |  |
| `boomerangSpeedY` | float | 0 | Vertical launch speed component of the boomerang. |
| `catchFrameRate` | float | 0.045 | Frame rate of the catch animation when the boomerang returns. |

## Animation defaults

| Field | Default |
|-------|---------|
| `animationColumn` | 17 |
| `animationRow` | 5 |
| `animationFrameCount` | 8 |
| `triggerFrame` | 4 |
| `spawnOffsetX` | 6 |
| `spawnOffsetY` | 15 |
