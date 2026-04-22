- **Source bro:** The Brocketeer
- **Preset for JSON:** `"Brocketeer"`

## JSON

Minimum configuration, all defaults:

```json
{
  "special": {
    "preset": "Brocketeer"
  }
}
```

With overrides:

```json
{
  "special": {
    "preset": "Brocketeer",
    "blastDamage": 35,
    "blastXRange": 100,
    "suspendedAirdashDelayTime": 0.3
  }
}
```

## Fields

[[All common ability options|Common-Ability-Options]] are supported. Fields unique to this preset:

| Field | Type | Default | Purpose |
|-------|------|---------|---------|
| `downSlamInvulnerabilityTime` | float | 0.33 |  |
| `blastDamage` | int | 25 | Damage dealt to enemies on dive impact. |
| `blastXRange` | float | 80 | Horizontal radius of the dive impact explosion, in world units. |
| `blastYRange` | float | 30 | Vertical radius of the dive impact explosion, in world units. |
| `blastXI` | float | 300 | Horizontal knockback impulse applied to enemies on dive impact. |
| `blastYI` | float | 380 | Vertical knockback impulse applied to enemies on dive impact. |
| `blastGroundDamage` | int | 15 | Damage dealt to ground tiles on dive impact. |
| `blastGroundRange` | float | 36 | Radius of ground tile damage on dive impact, in world units. |
| `dashDamage` | float | 2 | Damage per hit dealt to enemies during the diagonal dash phase. |
| `dashDamageRate` | float | 0.025 | Seconds between successive dash-phase damage ticks. |
| `dashDamageRange` | float | 9 | Radius of each dash-phase damage check, in world units. |
| `suspendedAirdashDelayTime` | float | 0.45 | Maximum seconds spent in the suspended-hang phase before automatically committing to the dive. |
| `enableStampAnimation` | bool | true | When true, plays the stamp landing animation after a ground impact. |
| `stampAnimationRow` | int | 8 |  |
| `stampAnimationStartColumn` | int | 6 |  |
| `stampAnimationEndFrame` | int | 7 |  |
| `stampFrameRate` | float | 0.09 |  |
| `dashBlastSoundVolume` | float | 0.6 | Volume of the dive impact sound played by `MakeDashBlast`. |
| `jetpackLiftSound` | AudioClip | sourced from bro |  |
| `jetpackDiveSound` | AudioClip | sourced from bro |  |
| `special2Sounds` | string[] | sourced from bro | Sound played on dive impact. |

## Animation defaults

The constructor sets no animation fields. The animation row, column, frameCount, and frameRate all use [[common defaults|Common-Ability-Options#animation-all-abilities]].
