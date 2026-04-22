- **Source bro:** Broden
- **Preset for JSON:** `"Broden"`

## JSON

Minimum configuration, all defaults:

```json
{
  "special": {
    "preset": "Broden"
  }
}
```

With overrides:

```json
{
  "special": {
    "preset": "Broden",
    "dashSpeed": 300,
    "dashDuration": 0.4,
    "explosiveEndDamage": 20
  }
}
```

## Fields

[[All common ability options|Common-Ability-Options]] are supported. Fields unique to this preset:

| Field | Type | Default | Purpose |
|-------|------|---------|---------|
| `dashSpeed` | float | 240 | Horizontal speed during the dash. |
| `dashDuration` | float | 0.5 | How long the dash lasts in seconds. |
| `dashCooldown` | float | 0.55 | Minimum time between consecutive dashes. |
| `specialSoundVolume` | float | 0.7 | Volume of the dash initiation sound. |
| `deflectRange` | float | 16 | Radius within which incoming projectiles are deflected during the dash. |
| `terrainDamage` | int | 3 | Damage dealt to terrain per dash tick. |
| `explosiveEndDamage` | int | 15 | Damage dealt to terrain by the explosion at the end of the dash. |
| `explosiveEndRange` | float | 24 | Blast radius of the end-of-dash explosion. |
| `impaleRange` | float | 8 | Radius used when checking for impale targets laterally. |
| `impaleSearchAhead` | float | 12 | How far ahead of the bro to probe for the next impale target. |
| `sliceVolume` | float | 0.7 |  |
| `special2Sounds` | string[] | sourced from bro |  |
| `postDashXIBlast` | float | -170 | Horizontal blast impulse applied to the bro after the dash ends. |
| `postDashSpinUpTime` | float | 0.11 | Duration of the upward spin-up phase after the dash ends. |
| `spinSpriteColumn` | int | 11 | Sprite sheet column for the dash spin animation. |
| `spinSpriteRow` | int | 9 | Sprite sheet row for the grounded spin animation after the dash. |
| `spinJumpSpriteRow` | int | 10 | Sprite sheet row for the airborne spin animation after the dash. |

## Animation defaults

This preset sets no animation fields in its constructor. The base `SpecialAbility` defaults apply (`animationRow` 5, `animationColumn` 17, `animationFrameCount` 8, `frameRate` 0.0334, `triggerFrame` 4).
