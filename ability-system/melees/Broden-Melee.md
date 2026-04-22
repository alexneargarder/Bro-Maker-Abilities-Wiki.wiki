- **Source bro:** Broden
- **Preset for JSON:** `"Broden"`

## JSON

Minimum configuration, all defaults:

```json
{
  "melee": {
    "preset": "Broden"
  }
}
```

With overrides:

```json
{
  "melee": {
    "preset": "Broden",
    "damage": 10,
    "knockbackY": 800
  }
}
```

## Fields

[[All common ability options|Common-Ability-Options]] are supported. Fields unique to this preset:

| Field | Type | Default | Purpose |
|-------|------|---------|---------|
| `alternateMeleeMissSounds` | AudioClip[] | from Broden prefab |  |

## Animation defaults

| Field | Default |
|-------|---------|
| `animationRow` | 8 |
| `animationColumn` | 22 |
| `frameRate` | 0.033 |
| `restartFrame` | 1 |
