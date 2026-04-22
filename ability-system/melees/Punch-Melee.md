- **Source bro:** None (shared base)
- **Preset for JSON:** `"Punch"`

## JSON

Minimum configuration, all defaults:

```json
{
  "melee": {
    "preset": "Punch"
  }
}
```

With overrides:

```json
{
  "melee": {
    "preset": "Punch",
    "normalDamage": 6,
    "jetpackDamage": 15,
    "punchOffset": 8
  }
}
```

## Fields

[[All common ability options|Common-Ability-Options]] are supported. Fields unique to this preset:

| Field | Type | Default | Purpose |
|-------|------|---------|---------|
| `punchOffset` | float | 6 | Forward offset from the bro center to the punch hit origin. |
| `normalDamage` | int | 4 |  |
| `jetpackDamage` | int | 10 |  |
| `normalKnockbackX` | float | 250 |  |
| `jetpackKnockbackX` | float | 600 |  |
| `normalTerrainDamage` | int | 2 |  |
| `jetpackTerrainDamage` | int | 10 |  |
| `normalKickRange` | float | 25 | Door kick range for normal punch. |
| `jetpackKickRange` | float | 50 | Door kick range for jetpack punch. |
| `jetpackHitYBoost` | float | 80 | Y velocity added on jetpack-punch hit or terrain hit. |
| `jetpackHitXBlast` | float | -90 | Horizontal blast impulse applied on jetpack-punch hit or terrain hit. |
| `hitSoundVolume` | float | 0.5 | Volume for alternate melee hit sound. |
| `missSoundVolume` | float | 0.15 | Volume for miss sound. |

## Animation defaults

| Field | Default |
|-------|---------|
| `animationRow` | 9 |
| `animationFrameCount` | 9 |
| `restartFrame` | 0 |
| `knockbackY` | 250 |
