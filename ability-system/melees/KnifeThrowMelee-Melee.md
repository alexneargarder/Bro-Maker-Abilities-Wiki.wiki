- **Source bro:** None (shared base)
- **Preset for JSON:** `"KnifeThrowMelee"`

## JSON

Minimum configuration, all defaults:

```json
{
  "melee": {
    "preset": "KnifeThrowMelee"
  }
}
```

With overrides:

```json
{
  "melee": {
    "preset": "KnifeThrowMelee",
    "attackSounds": ["path/to/sound.wav"],
    "animationColumn": 20
  }
}
```

## Fields

[[All common ability options|Common-Ability-Options]] are supported. Fields unique to this preset:

| Field | Type | Default | Purpose |
|-------|------|---------|---------|
| `attackSounds` | AudioClip[] | Blade's attack sounds |  |

## Animation defaults

| Field | Default |
|-------|---------|
| `animationRow` | 7 |
| `restartFrame` | 3 |
