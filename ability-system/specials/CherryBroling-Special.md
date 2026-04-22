- **Source bro:** Cherry Broling
- **Preset for JSON:** `"CherryBroling"`

## JSON

Minimum configuration, all defaults:

```json
{
  "special": {
    "preset": "CherryBroling"
  }
}
```

With overrides:

```json
{
  "special": {
    "preset": "CherryBroling",
    "duckingSpeedX": 500,
    "duckingRecoilX": 80
  }
}
```

## Fields

[[All common ability options|Common-Ability-Options]] are supported. Fields unique to this preset:

| Field | Type | Default | Purpose |
|-------|------|---------|---------|
| `duckingSpeedX` | float | 400 | Horizontal rocket speed when fired while ducking on the ground. |
| `duckingRecoilX` | float | 60 | Horizontal blast-back applied to the bro when firing the ducking rocket. |
| `fireLeftDirection` | Vector3 | (-160, -330, 0) |  |
| `fireDownDirection` | Vector3 | (0, -370, 0) |  |
| `fireRightDirection` | Vector3 | (160, -330, 0) |  |

## Animation defaults

| Field | Default |
|-------|---------|
| `animationRow` | 8 |
| `frameRate` | 0.04 |
| `spawnOffsetX` | 10 |
| `spawnOffsetY` | 6 |
