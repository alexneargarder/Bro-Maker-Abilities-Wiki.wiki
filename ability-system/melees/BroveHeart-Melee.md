- **Source bro:** Bro Heart
- **Preset for JSON:** `"BroveHeart"`

## JSON

Minimum configuration, all defaults:

```json
{
  "melee": {
    "preset": "BroveHeart"
  }
}
```

With overrides:

```json
{
  "melee": {
    "preset": "BroveHeart",
    "enemySwordDamage": 10,
    "groundSwordDamage": 14,
    "sliceVolume": 0.9
  }
}
```

## Fields

[[All common ability options|Common-Ability-Options]] are supported. Fields unique to this preset:

| Field | Type | Default | Purpose |
|-------|------|---------|---------|
| `sliceVolume` | float | sourced from bro |  |
| `wallHitVolume` | float | sourced from bro |  |
| `groundSwordDamage` | int | sourced from bro |  |
| `enemySwordDamage` | int | sourced from bro |  |

## Animation defaults

No animation fields are set in the constructor. All animation coordinates use their [[Common-Ability-Options]] defaults.
