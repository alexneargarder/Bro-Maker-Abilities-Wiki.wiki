- **Source bro:** Time Bro
- **Preset for JSON:** `"TimeBro"`

## JSON

Minimum configuration, all defaults:

```json
{
  "special": {
    "preset": "TimeBro"
  }
}
```

With overrides:

```json
{
  "special": {
    "preset": "TimeBro",
    "timeBoostDuration": 3,
    "timeScale": 0.25,
    "soundVolume": 0.9
  }
}
```

## Fields

[[All common ability options|Common-Ability-Options]] are supported. Fields unique to this preset:

| Field | Type | Default | Purpose |
|-------|------|---------|---------|
| `timeBoostDuration` | float | 2 | Seconds the global time boost lasts. |
| `heroBoostDuration` | float | 2.3 | Seconds the hero speed boost lasts. |
| `colorShiftDuration` | float | 2.2 | Seconds the slow-motion color shift effect lasts. |
| `timeScale` | float | 0.35 | Time scale applied to the game during bullet time. |
| `soundPitch` | float | 0.5 | Audio pitch applied during bullet time. |
| `soundVolume` | float | 0.7 | Playback volume for the special activation sound. |
| `special3Sounds` | string[] | sourced from bro | Sound played on special activation. |

## Animation defaults

| Field | Default |
|-------|---------|
| `animationColumn` | 17 |
| `animationRow` | 5 |
| `animationFrameCount` | 8 |
| `triggerFrame` | 4 |
