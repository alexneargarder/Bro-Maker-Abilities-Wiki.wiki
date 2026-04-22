- **Source bro:** Ash Brolliams
- **Preset for JSON:** `"AshBrolliams"`

## JSON

Minimum configuration, all defaults:

```json
{
  "melee": {
    "preset": "AshBrolliams"
  }
}
```

With overrides:

```json
{
  "melee": {
    "preset": "AshBrolliams",
    "chainsawStart": "sounds/my_chainsaw_start.wav",
    "chainsawSpin": "sounds/my_chainsaw_spin.wav",
    "chainsawWindDown": "sounds/my_chainsaw_wind.wav"
  }
}
```

## Fields

[[All common ability options|Common-Ability-Options]] are supported. Fields unique to this preset:

| Field | Type | Default | Purpose |
|-------|------|---------|---------|
| `chainsawStart` | AudioClip | from Ash Brolliams prefab |  |
| `chainsawSpin` | AudioClip | from Ash Brolliams prefab |  |
| `chainsawWindDown` | AudioClip | from Ash Brolliams prefab |  |

## Animation defaults

| Field | Default |
|-------|---------|
| `animationColumn` | 24 |
| `animationRow` | 9 |
| `jumpingAnimationRow` | 10 |
