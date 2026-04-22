- **Source bro:** Colonel James Broddock
- **Preset for JSON:** `"ColonelJamesBroddock"`

## JSON

Minimum configuration, all defaults:

```json
{
  "special": {
    "preset": "ColonelJamesBroddock"
  }
}
```

With overrides:

```json
{
  "special": {
    "preset": "ColonelJamesBroddock",
    "shootSpeedX": 300,
    "shootSpeedY": 80,
    "momentumX": 0.6
  }
}
```

## Fields

[[All common ability options|Common-Ability-Options]] are supported. Fields unique to this preset:

| Field | Type | Default | Purpose |
|-------|------|---------|---------|
| `grenadeName` | string | `"Cluster"` | Name of the grenade prefab launched during the special. |
| `shootSpeedX` | float | 250 | Horizontal launch speed for a standard (non-ducking) throw. |
| `shootSpeedY` | float | 60 | Vertical launch speed for a standard (non-ducking) throw. |
| `duckingSpeedMultiplier` | float | 0.3 | Multiplier applied to `shootSpeedX` when throwing while ducking. |
| `duckingSpeedY` | float | 25 | Vertical launch speed used when throwing while ducking. |
| `momentumX` | float | 0.45 | Fraction of the bro's current horizontal velocity added to the throw speed. |
| `momentumY` | float | 0.3 | Fraction of the bro's current upward velocity added to the throw speed. |
| `attackSoundVolume` | float | 0.4 | Volume of the throw attack sound. |

## Animation defaults

| Field | Default |
|-------|---------|
| `spawnOffsetX` | 6 |
| `spawnOffsetY` | 10 |
