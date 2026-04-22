- **Source bro:** The Brode
- **Preset for JSON:** `"TheBrode"`

## JSON

Minimum configuration, all defaults:

```json
{
  "special": {
    "preset": "TheBrode"
  }
}
```

With overrides:

```json
{
  "special": {
    "preset": "TheBrode",
    "palmDamage": 5,
    "dashSpeed": 400,
    "maxHoldFrames": 15
  }
}
```

## Fields

[[All common ability options|Common-Ability-Options]] are supported. Fields unique to this preset:

| Field | Type | Default | Purpose |
|-------|------|---------|---------|
| `palmDamage` | int | 3 | Damage dealt per palm strike hit. |
| `palmXRange` | float | 8 | Horizontal hit radius of the palm strike, in world units. |
| `palmYRange` | float | 8 | Vertical hit radius of the palm strike, in world units. |
| `palmXOffset` | float | 8 | Horizontal offset from the bro's position to the palm strike origin. |
| `palmYOffset` | float | 13 | Vertical offset from the bro's position to the palm strike origin. |
| `palmXI` | float | 480 | Horizontal knockback impulse applied to struck enemies. |
| `palmYI` | float | 220 | Vertical knockback impulse applied to struck enemies. |
| `specialSoundVolume` | float | 0.7 | Playback volume for the special attack sounds. |
| `hitShakeAmount` | float | 0.6 | Camera shake magnitude on a successful palm hit. |
| `hitShakeDuration` | float | 3 | Camera shake duration on a successful palm hit. |
| `dashSpeed` | float | 300 | Horizontal speed applied to the bro during the dash frames of the strike. |
| `failCooldown` | float | 1.5 | Cooldown in seconds after a failed strike before the special can be used again. |
| `maxHoldFrames` | int | 10 | Maximum animation frames the palm hold extends while waiting to connect. |
| `cooldownSpeedMultiplier` | float | 0.5 | Movement speed multiplier applied to the bro during the post-miss cooldown. |
| `special3Sounds` | string[] | sourced from bro | Sound played on a successful palm hit. |

## Animation defaults

| Field | Default |
|-------|---------|
| `animationRow` | 7 |
| `animationColumn` | 25 |
| `animationFrameCount` | 8 |
| `triggerFrame` | 3 |
