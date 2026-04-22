- **Source bro:** Burt Brommer
- **Preset for JSON:** `"BurtBrommer"`

## JSON

Minimum configuration, all defaults:

```json
{
  "melee": {
    "preset": "BurtBrommer"
  }
}
```

With overrides:

```json
{
  "melee": {
    "preset": "BurtBrommer",
    "normalDamage": 6,
    "jetpackDamage": 12,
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
| `restartFrame` | 0 |
| `animationFrameCount` | 9 |
| `knockbackY` | 250 |
