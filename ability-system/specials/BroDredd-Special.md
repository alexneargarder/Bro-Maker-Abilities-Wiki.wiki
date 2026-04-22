- **Source bro:** Bro Dredd
- **Preset for JSON:** `"BroDredd"`

## JSON

Minimum configuration, all defaults:

```json
{
  "special": {
    "preset": "BroDredd"
  }
}
```

With overrides:

```json
{
  "special": {
    "preset": "BroDredd",
    "rocketSpeed": 120,
    "spawnOffsetX": 8
  }
}
```

## Fields

[[All common ability options|Common-Ability-Options]] are supported. Fields unique to this preset:

| Field | Type | Default | Purpose |
|-------|------|---------|---------|
| `rocketSpeed` | float | 90 | Initial horizontal launch speed of the remote rocket. |

## Animation defaults

| Field | Default |
|-------|---------|
| `animationColumn` | 17 |
| `animationRow` | 5 |
| `animationFrameCount` | 8 |
| `triggerFrame` | 4 |
| `spawnOffsetX` | 6 |
| `spawnOffsetY` | 11 |
