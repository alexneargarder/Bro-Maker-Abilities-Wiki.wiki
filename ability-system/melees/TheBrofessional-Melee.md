- **Source bro:** The Brofessional
- **Preset for JSON:** `"TheBrofessional"`

## JSON

Minimum configuration, all defaults:

```json
{
  "melee": {
    "preset": "TheBrofessional"
  }
}
```

With overrides:

```json
{
  "melee": {
    "preset": "TheBrofessional",
    "teleportRow": 7,
    "teleportInColumn": 23,
    "teleportOutColumn": 28,
    "maxTeleportHoldFrames": 20
  }
}
```

## Fields

[[All common ability options|Common-Ability-Options]] are supported. Fields unique to this preset:

| Field | Type | Default | Purpose |
|-------|------|---------|---------|
| `teleportRow` | int | 7 |  |
| `teleportInColumn` | int | 23 |  |
| `teleportOutColumn` | int | 28 |  |
| `maxTeleportHoldFrames` | int | 30 |  |
| `attack2Sounds` | AudioClip[] | The Brofessional's attack2 sounds |  |
| `attack3Sounds` | AudioClip[] | The Brofessional's attack3 sounds |  |

## Animation defaults

| Field | Default |
|-------|---------|
| `animationColumn` | 21 |
