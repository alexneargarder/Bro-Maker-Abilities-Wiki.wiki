- **Source bro:** The Brolander
- **Preset for JSON:** `"TheBrolander"`

## JSON

Minimum configuration, all defaults:

```json
{
  "melee": {
    "preset": "TheBrolander"
  }
}
```

With overrides:

```json
{
  "melee": {
    "preset": "TheBrolander",
    "electricPunchChargeRate": 1.5,
    "electricPunchDamage": 2,
    "chargedDamage": 20
  }
}
```

## Fields

[[All common ability options|Common-Ability-Options]] are supported. Fields unique to this preset:

### PunchMelee base fields

| Field | Type | Default | Purpose |
|-------|------|---------|---------|
| `punchOffset` | float | 6 | Forward offset from the bro center to the punch hit origin. |
| `normalDamage` | int | 5 |  |
| `jetpackDamage` | int | 10 |  |
| `normalKnockbackX` | float | 120 |  |
| `jetpackKnockbackX` | float | 600 |  |
| `normalTerrainDamage` | int | 2 |  |
| `jetpackTerrainDamage` | int | 10 |  |
| `normalKickRange` | float | 25 | Door kick range for normal punch. |
| `jetpackKickRange` | float | 50 | Door kick range for jetpack punch. |
| `jetpackHitYBoost` | float | 80 | Y velocity added on jetpack-punch hit or terrain hit. |
| `jetpackHitXBlast` | float | -90 | Horizontal blast impulse applied on jetpack-punch hit or terrain hit. |
| `hitSoundVolume` | float | 0.5 | Volume for alternate melee hit sound. |
| `missSoundVolume` | float | 0.15 | Volume for miss sound. |

### TheBrolanderMelee own fields

| Field | Type | Default | Purpose |
|-------|------|---------|---------|
| `electricPunchChargeRate` | float | 1 | Charge accumulated per second toward the electric punch threshold. |
| `electricPunchChargeThreshold` | float | 1.5 | Charge level required to trigger the electric burst on punch. |
| `electricPunchDamage` | int | 1 | Damage dealt by the electric burst to each unit hit. |
| `electricPunchRangeX` | float | 22 | Horizontal range of the electric burst hit detection. |
| `electricPunchRangeY` | float | 14 | Vertical range of the electric burst hit detection. |
| `chargedDamage` | int | 15 | Damage dealt by the punch when special ammo is 2 or more (charged state). |
| `chargedKnockbackX` | float | 250 | Horizontal knockback applied to the target when punching in charged state. |
| `chargedKnockbackY` | float | 250 | Vertical knockback applied to the target when punching in charged state. |
| `normalKnockbackY` | float | 100 | Vertical knockback applied to the target on a normal (uncharged) punch. |

## Animation defaults

| Field | Default |
|-------|---------|
| `animationRow` | 9 |
| `animationFrameCount` | 9 |
| `restartFrame` | 0 |
| `knockbackY` | 250 |
| `normalDamage` | 5 |
| `normalKnockbackX` | 120 |
