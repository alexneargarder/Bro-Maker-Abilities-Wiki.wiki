- **Source bro:** Xebro
- **Preset for JSON:** `"Xebro"`

## JSON

Minimum configuration, all defaults:

```json
{
  "melee": {
    "preset": "Xebro"
  }
}
```

With overrides:

```json
{
  "melee": {
    "preset": "Xebro",
    "flipJumpYI": 180,
    "flipKickDamage": 7,
    "flipKickRange": 22
  }
}
```

## Fields

[[All common ability options|Common-Ability-Options]] are supported. Fields unique to this preset:

| Field | Type | Default | Purpose |
|-------|------|---------|---------|
| `flipJumpYI` | float | 160 |  |
| `flipGravityM` | float | 0.7 |  |
| `warCryVolume` | float | 0.1 |  |
| `wallInFrontAttackDistance` | float | 24 |  |
| `flipKickColumn` | int | 19 |  |
| `flipKickHitFrame` | int | 4 | Frame index within the flip animation at which the hit detection fires. |
| `flipKickDamage` | int | 5 | Damage dealt by the flip kick hit. |
| `flipKickRange` | float | 19 | Radius of the flip kick hit detection. |
| `flipKickAttackVolume` | float | 0.6 | Volume of the flip kick attack sound effect. |

## Animation defaults

| Field | Default |
|-------|---------|
| `animationRow` | 11 |
