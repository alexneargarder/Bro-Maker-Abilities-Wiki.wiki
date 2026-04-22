- **Source bro:** Dirty Brorry
- **Preset for JSON:** `"DirtyHarry"`

## JSON

Minimum configuration, all defaults:

```json
{
  "melee": {
    "preset": "DirtyHarry"
  }
}
```

With overrides:

```json
{
  "melee": {
    "preset": "DirtyHarry",
    "damage": 6,
    "knockbackX": 300
  }
}
```

## Fields

[[All common ability options|Common-Ability-Options]] are supported. Fields unique to this preset:

| Field | Type | Default | Purpose |
|-------|------|---------|---------|
| `alternateMeleeHitSound2` | AudioClip[] | from Dirty Harry prefab |  |

## Animation defaults

| Field | Default |
|-------|---------|
| `animationRow` | 9 |
| `restartFrame` | 4 |
