Teleports the bro to a nearby enemy on double-tap-down.

- **Source bro:** Broden
- **Preset for JSON:** `"Broden"`

## JSON

Minimum configuration, all defaults:

```json
{
  "passives": [
    {
      "preset": "Broden"
    }
  ]
}
```

With overrides:

```json
{
  "passives": [
    {
      "preset": "Broden",
      "doubleTapWindow": 0.25,
      "alertSuppressionTime": 1.0
    }
  ]
}
```

## Fields

[[All common ability options|Common-Ability-Options]] are supported. Fields unique to this preset:

| Field | Type | Default | Purpose |
|-------|------|---------|---------|
| `doubleTapWindow` | float | 0.2 | Maximum time between two down-presses that counts as a double-tap, in seconds. |
| `teleportYBoost` | float | 160 | Upward velocity impulse applied at the midpoint of the teleport animation. |
| `reverseAnimationColumn` | int | 25 |  |
| `searchRangeNear` | float | 32 | Radius of the close-range mook search for teleport target selection, in world units. |
| `searchRangeFarX` | float | 90 | Horizontal radius of the far-range mook search for teleport target selection, in world units. |
| `searchRangeFarY` | float | 44 | Vertical radius of the far-range mook search for teleport target selection, in world units. |
| `alertSuppressionTime` | float | 0.5 | Duration after teleport during which nearby mooks are not alerted, in seconds. |
| `teleportSounds` | string[] | sourced from bro | Sounds played at teleport start and end. |

## Animation defaults

| Field | Default |
|-------|---------|
| `animationRow` | 13 |
| `frameRate` | 0.025 |
