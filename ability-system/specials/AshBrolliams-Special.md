- **Source bro:** Ash Brolliams
- **Preset for JSON:** `"AshBrolliams"`

## JSON

Minimum configuration, all defaults:

```json
{
  "special": {
    "preset": "AshBrolliams"
  }
}
```

With overrides:

```json
{
  "special": {
    "preset": "AshBrolliams",
    "rampageDuration": 7.0,
    "chainsawDamage": 2,
    "panicRange": 80
  }
}
```

## Fields

[[All common ability options|Common-Ability-Options]] are supported. Fields unique to this preset:

| Field | Type | Default | Purpose |
|-------|------|---------|---------|
| `rampageDuration` | float | 5.5 | How long the rampage lasts in seconds. |
| `rampageDamageRate` | float | 0.03334 | Seconds between each chainsaw damage tick during rampage. |
| `chainsawDamage` | int | 1 | Damage per chainsaw tick against units. |
| `chainsawRange` | float | 16 | Horizontal hit range of the chainsaw sweep. |
| `chainsawYRange` | float | 16 | Vertical hit range of the chainsaw sweep. |
| `chainsawHitXI` | float | 70 | Horizontal impulse applied to units hit by the chainsaw. |
| `chainsawHitYI` | float | 70 | Vertical impulse applied to units hit by the chainsaw. |
| `deflectRange` | float | 20 | Radius within which incoming projectiles are deflected during rampage. |
| `panicRange` | float | 64 | Horizontal radius within which nearby enemies are panicked each tick. |
| `panicYRange` | float | 16 | Vertical radius within which nearby enemies are panicked each tick. |
| `panicDuration` | float | 0.5 | How long the panic effect lasts on affected enemies. |
| `groundDamage` | int | 3 | Damage dealt to terrain per chainsaw tick. |
| `speedForwardMultiplier` | float | 1.6 | Speed multiplier applied when moving in the facing direction during rampage. |
| `speedDefaultMultiplier` | float | 1.3 | Speed multiplier applied when not actively moving forward during rampage. |
| `endInvulnerableTime` | float | 0.5 | Duration of the invulnerability window granted when rampage ends. |
| `bloodyAvatarThreshold` | int | 15 | Number of red-blood chainsaw hits before the HUD avatar switches to the bloody sprite. |
| `rampageGunColumn` | int | 11 | Sprite sheet column of the first rampage gun animation frame. |
| `rampageGunHitOffset` | int | 3 | Column offset added when the chainsaw hit an enemy on the last frame. |
| `effortSounds` | string[] | sourced from bro |  |
| `chainsawStart` | AudioClip | sourced from bro |  |
| `chainsawSpin` | AudioClip | sourced from bro |  |
| `chainsawWindDown` | AudioClip | sourced from bro |  |

## Animation defaults

This preset sets no animation fields in its constructor. The base `SpecialAbility` defaults apply (`animationRow` 5, `animationColumn` 17, `animationFrameCount` 8, `frameRate` 0.0334, `triggerFrame` 4).
