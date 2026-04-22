- **Source bro:** Broniversal Soldier
- **Preset for JSON:** `"BroniversalSoldier"`

## JSON

Minimum configuration, all defaults:

```json
{
  "melee": {
    "preset": "BroniversalSoldier"
  }
}
```

With overrides:

```json
{
  "melee": {
    "preset": "BroniversalSoldier",
    "splitKickRow": 11,
    "jumpingFallingRow": 12
  }
}
```

## Fields

[[All common ability options|Common-Ability-Options]] are supported. Fields unique to this preset:

| Field | Type | Default | Purpose |
|-------|------|---------|---------|
| `splitKickRow` | int | 10 |  |
| `jumpingFallingRow` | int | 11 |  |
| `alternateMeleeMissSounds` | AudioClip[] | from Broniversal Soldier prefab |  |

## Animation defaults

| Field | Default |
|-------|---------|
| `animationColumn` | 24 |
| `animationRow` | 9 |
