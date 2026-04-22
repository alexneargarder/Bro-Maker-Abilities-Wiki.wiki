- **Source bro:** Lee Broxmas
- **Preset for JSON:** `"LeeBroxmas"`

## JSON

Minimum configuration, all defaults:

```json
{
  "special": {
    "preset": "LeeBroxmas"
  }
}
```

With overrides:

```json
{
  "special": {
    "preset": "LeeBroxmas",
    "knifeSprayCount": 6,
    "knifeSpraySpeed": 500,
    "sprayAngleOffset": -20
  }
}
```

## Fields

[[All common ability options|Common-Ability-Options]] are supported. Fields unique to this preset:

| Field | Type | Default | Purpose |
|-------|------|---------|---------|
| `projectileName` | string | `"KnifeSpray"` | Name of the projectile prefab used for each thrown knife. |
| `knifeSpraySpeed` | float | 420 |  |
| `knifeSprayCount` | int | 4 |  |
| `throwSoundVolume` | float | 0.44 | Playback volume for the throw sound. |
| `sprayAngleOffset` | float | -18.25 | Base angle offset applied to the spray direction, in degrees. |
| `sprayAngleStep1` | float | 9.5 | Per-knife angle step applied based on fire index mod 3, in degrees. |
| `sprayAngleStep2` | float | 4.5 | Per-knife angle step applied based on fire index mod 6, in degrees. |
| `xSpeedVarianceMin` | float | 0.95 | Minimum random multiplier for each knife's horizontal speed. |
| `xSpeedVarianceMax` | float | 1.125 | Maximum random multiplier for each knife's horizontal speed. |
| `ySpeedVarianceMin` | float | 0.9 | Minimum random multiplier for each knife's vertical speed. |
| `ySpeedVarianceMax` | float | 1.125 | Maximum random multiplier for each knife's vertical speed. |
| `upDiagonalColumn` | int | 4 |  |
| `upColumn` | int | 8 |  |
| `downDiagonalColumn` | int | 12 |  |
| `downColumn` | int | 16 |  |

## Animation defaults

| Field | Default |
|-------|---------|
| `animationRow` | 8 |
| `animationColumn` | 0 |
