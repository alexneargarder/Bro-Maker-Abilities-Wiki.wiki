- **Source bro:** MacBrover
- **Preset for JSON:** `"MacBrover"`

## JSON

Minimum configuration, all defaults:

```json
{
  "special": {
    "preset": "MacBrover"
  }
}
```

With overrides:

```json
{
  "special": {
    "preset": "MacBrover",
    "standingSpeedX": 150,
    "standingSpeedY": 120,
    "momentumX": 0.9
  }
}
```

## Fields

[[All common ability options|Common-Ability-Options]] are supported. Fields unique to this preset:

| Field | Type | Default | Purpose |
|-------|------|---------|---------|
| `specialSoundVolume` | float | 0.5 | Playback volume for the throw sound. |
| `standingSpeedX` | float | 100 | Horizontal launch speed when standing. |
| `standingSpeedY` | float | 100 | Vertical launch speed when standing. |
| `duckingSpeedX` | float | 35 | Horizontal launch speed when ducking. |
| `duckingSpeedY` | float | 70 | Vertical launch speed when ducking. |
| `momentumX` | float | 0.7 | Fraction of the bro's horizontal velocity added to the turkey's launch speed when standing. |
| `momentumY` | float | 0.5 | Fraction of the bro's upward velocity added to the turkey's launch speed when standing. |
| `duckingMomentumX` | float | 0.3 | Fraction of the bro's horizontal velocity added to the turkey's launch speed when ducking. |

## Animation defaults

The constructor sets no animation fields. The animation row, column, frameCount, and frameRate all use [[common defaults|Common-Ability-Options#animation-all-abilities]].

### Preset defaults

| Field | Default |
|-------|---------|
| `spawnOffsetX` | 6 |
| `spawnOffsetY` | 6.5 |
