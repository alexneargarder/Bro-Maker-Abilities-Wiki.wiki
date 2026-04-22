- **Source bro:** None (shared base)
- **Preset for JSON:** `"SplitKickMelee"`

## JSON

Minimum configuration, all defaults:

```json
{
  "melee": {
    "preset": "SplitKickMelee"
  }
}
```

With overrides:

```json
{
  "melee": {
    "preset": "SplitKickMelee",
    "splitKickRow": 10,
    "jumpingFallingRow": 11
  }
}
```

## Fields

[[All common ability options|Common-Ability-Options]] are supported. Fields unique to this preset:

| Field | Type | Default | Purpose |
|-------|------|---------|---------|
| `splitKickRow` | int | 10 |  |
| `jumpingFallingRow` | int | 11 |  |
| `alternateMeleeMissSounds` | AudioClip[] | TimeBroVanDamme's alternate miss sounds |  |

## Animation defaults

| Field | Default |
|-------|---------|
| `animationColumn` | 24 |
| `animationRow` | 9 |
