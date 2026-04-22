- **Source bro:** Xebro
- **Preset for JSON:** `"Xebro"`

## JSON

Minimum configuration, all defaults:

```json
{
  "special": {
    "preset": "Xebro"
  }
}
```

With overrides:

```json
{
  "special": {
    "preset": "Xebro",
    "throwSoundVolume": 0.7,
    "spawnOffsetX": 8,
    "spawnOffsetY": 8
  }
}
```

## Fields

[[All common ability options|Common-Ability-Options]] are supported. Fields unique to this preset:

| Field | Type | Default | Purpose |
|-------|------|---------|---------|
| `throwSoundVolume` | float | 0.5 | Playback volume for the throw sound. |

## Animation defaults

| Field | Default |
|-------|---------|
| `animationColumn` | 17 |
| `animationRow` | 5 |
| `animationFrameCount` | 8 |
| `triggerFrame` | 4 |
| `spawnOffsetX` | 6.5 |
| `spawnOffsetY` | 6.5 |
