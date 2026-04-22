- **Source bro:** Brochete
- **Preset for JSON:** `"Brochete"`

## JSON

Minimum configuration, all defaults:

```json
{
  "melee": {
    "preset": "Brochete"
  }
}
```

With overrides:

```json
{
  "melee": {
    "preset": "Brochete",
    "damage": 6,
    "knockbackX": 150
  }
}
```

## Fields

[[All common ability options|Common-Ability-Options]] are supported. Fields unique to this preset:

| Field | Type | Default | Purpose |
|-------|------|---------|---------|
| `alternateMeleeHitSounds2` | AudioClip[] | from Brochete prefab |  |

## Animation defaults

| Field | Default |
|-------|---------|
| `animationColumn` | 25 |
| `animationRow` | 9 |
