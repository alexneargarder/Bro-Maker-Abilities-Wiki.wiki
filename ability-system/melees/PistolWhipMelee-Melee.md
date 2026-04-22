- **Source bro:** None (shared base)
- **Preset for JSON:** `"PistolWhipMelee"`

## JSON

Minimum configuration, all defaults:

```json
{
  "melee": {
    "preset": "PistolWhipMelee"
  }
}
```

With overrides:

```json
{
  "melee": {
    "preset": "PistolWhipMelee",
    "damage": 6,
    "knockbackX": 200
  }
}
```

## Fields

[[All common ability options|Common-Ability-Options]] are supported. Fields unique to this preset:

_This preset adds no fields beyond the common ability options._

## Animation defaults

| Field | Default |
|-------|---------|
| `animationColumn` | 27 |
| `animationRow` | 9 |
| `animationFrameCount` | 7 |
| `endFrame` | 4 |
| `restartFrame` | 4 |
