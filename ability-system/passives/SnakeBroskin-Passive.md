Deploy a glider that steers with up and down input while airborne.

- **Source bro:** Snake Broskin
- **Preset for JSON:** `"SnakeBroskin"`

## JSON

Minimum configuration, all defaults:

```json
{
  "passives": [
    {
      "preset": "SnakeBroskin"
    }
  ]
}
```

With overrides:

```json
{
  "passives": [
    {
      "preset": "SnakeBroskin",
      "gliderTerminalVelocity": 500,
      "pitchRate": 240
    }
  ]
}
```

## Fields

[[All common ability options|Common-Ability-Options]] are supported. Fields unique to this preset:

| Field | Type | Default | Purpose |
|-------|------|---------|---------|
| `gliderTerminalVelocity` | float | 400 |  |
| `dragCoefficient` | float | 0.5 | Per-second drag multiplier applied to the velocity vector while gliding. |
| `pitchRate` | float | 180 | Degrees per second at which the glide vector rotates when the bro pitches up or down. |
| `gliderSound` | string | sourced from bro |  |
| `activateSounds` | string[] | sourced from bro |  |
| `deactivateSounds` | string[] | sourced from bro |  |

## Animation defaults

| Field | Default |
|-------|---------|
| `animationRow` | 10 |

## Conflicts

Conflicts with [[BrondleFly-Passive]].
