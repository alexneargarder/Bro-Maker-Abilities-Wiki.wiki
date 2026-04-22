- **Source bro:** Brommando
- **Preset for JSON:** `"Brommando"`

## JSON

Minimum configuration, all defaults:

```json
{
  "special": {
    "preset": "Brommando"
  }
}
```

With overrides:

```json
{
  "special": {
    "preset": "Brommando",
    "barageCount": 6,
    "rocketSpeed": 200,
    "barageInterval": 0.1
  }
}
```

## Fields

[[All common ability options|Common-Ability-Options]] are supported. Fields unique to this preset:

| Field | Type | Default | Purpose |
|-------|------|---------|---------|
| `barageProjectileName` | string | `"DrunkRocket"` | Name of the projectile prefab used for each barrage rocket. |
| `rocketSpeed` | float | 150 | Horizontal speed of each barrage rocket. |
| `rocketSpeedY` | float | 0 | Vertical speed of each barrage rocket. |
| `barageCount` | int | 4 |  |
| `barageInterval` | float | 0.1333 | Time in seconds between successive rockets in a barrage. |

## Animation defaults

| Field | Default |
|-------|---------|
| `animationRow` | 5 |
| `animationColumn` | 17 |
| `animationFrameCount` | 8 |
| `triggerFrame` | 4 |
| `spawnOffsetX` | 16 |
| `spawnOffsetY` | 6.5 |
