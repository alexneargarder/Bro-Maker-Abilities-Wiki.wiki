- **Source bro:** None (shared base)
- **Preset for JSON:** `"RoundhouseKickMelee"`

## JSON

Minimum configuration, all defaults:

```json
{
  "melee": {
    "preset": "RoundhouseKickMelee"
  }
}
```

With overrides:

```json
{
  "melee": {
    "preset": "RoundhouseKickMelee",
    "alternateMeleeMissSounds": ["path/to/miss.wav"],
    "animationColumn": 24
  }
}
```

## Fields

[[All common ability options|Common-Ability-Options]] are supported. Fields unique to this preset:

| Field | Type | Default | Purpose |
|-------|------|---------|---------|
| `alternateMeleeMissSounds` | AudioClip[] | BrodellWalker's alternate miss sounds |  |

## Animation defaults

| Field | Default |
|-------|---------|
| `animationRow` | 10 |
| `jumpingAnimationRow` | 9 |
| `animationColumn` | 24 |
