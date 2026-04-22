Toggle a hover in mid-air by pressing jump again while airborne.

- **Source bro:** Seth Brondle
- **Preset for JSON:** `"BrondleFly"`

## JSON

Minimum configuration, all defaults:

```json
{
  "passives": [
    {
      "preset": "BrondleFly"
    }
  ]
}
```

With overrides:

```json
{
  "passives": [
    {
      "preset": "BrondleFly",
      "hoverDuration": 6,
      "expireYBoost": 80
    }
  ]
}
```

## Fields

[[All common ability options|Common-Ability-Options]] are supported. Fields unique to this preset:

| Field | Type | Default | Purpose |
|-------|------|---------|---------|
| `hoverDuration` | float | 4 | Total hover duration available per jump, in seconds. |
| `yDampingRate` | float | 12 | Rate at which vertical velocity damps while hovering, applied as a per-second multiplier. |
| `xDampingIdle` | float | 5 | Rate at which horizontal velocity damps while hovering with no directional input. |
| `xDampingMoving` | float | 3 | Rate at which horizontal velocity damps while hovering with directional input held. |
| `initialYDampen` | float | 0.4 | Fraction of vertical velocity retained when hover starts with downward momentum. |
| `expireYBoost` | float | 40 | Upward velocity impulse applied when hover time expires naturally. |
| `cancelYBoost` | float | 90 | Upward velocity impulse applied when hover is cancelled by a second jump press. |
| `hoverClip` | string | sourced from bro |  |

## Animation defaults

| Field | Default |
|-------|---------|
| `animationRow` | 7 |
| `animationColumn` | 23 |
| `frameRate` | 0.033 |

## Conflicts

Conflicts with [[SnakeBroskin-Passive]].
