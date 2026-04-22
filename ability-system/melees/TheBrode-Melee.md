- **Source bro:** The Brode
- **Preset for JSON:** `"TheBrode"`

## JSON

Minimum configuration, all defaults:

```json
{
  "melee": {
    "preset": "TheBrode"
  }
}
```

With overrides:

```json
{
  "melee": {
    "preset": "TheBrode",
    "attackSounds": ["path/to/sound.wav"],
    "animationColumn": 20
  }
}
```

## Fields

[[All common ability options|Common-Ability-Options]] are supported. Fields unique to this preset:

### KnifeThrowMelee base fields

| Field | Type | Default | Purpose |
|-------|------|---------|---------|
| `attackSounds` | AudioClip[] | Blade's attack sounds |  |

### TheBrodeMelee own fields

_TheBrodeMelee adds no additional JSON-settable fields beyond KnifeThrowMelee._

## Animation defaults

| Field | Default |
|-------|---------|
| `animationRow` | 9 |
