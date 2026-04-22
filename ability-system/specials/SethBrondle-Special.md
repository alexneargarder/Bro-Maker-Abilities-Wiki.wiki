- **Source bro:** Seth Brondle
- **Preset for JSON:** `"SethBrondle"`

## JSON

Minimum configuration, all defaults:

```json
{
  "special": {
    "preset": "SethBrondle"
  }
}
```

With overrides:

```json
{
  "special": {
    "preset": "SethBrondle",
    "targetRange": 120,
    "cooldownTime": 0.2,
    "jumpYI": 150
  }
}
```

## Fields

[[All common ability options|Common-Ability-Options]] are supported. Fields unique to this preset:

| Field | Type | Default | Purpose |
|-------|------|---------|---------|
| `cooldownTime` | float | 0.12 | Minimum time in seconds between successive teleport uses. |
| `targetRange` | float | 80 | Maximum teleport range when searching for enemies or open spots. |
| `maxTargetAngle` | float | 50 | Maximum angle in degrees from the input direction when targeting an enemy. |
| `secondarySearchRange` | float | 32 | Radius for the secondary enemy scan around the resolved target position. |
| `teleportMinDistance` | float | 16 | Minimum distance that must be covered before ammo is consumed. |
| `teleportSoundVolume` | float | 0.5 | Volume of the teleport sound effect. |
| `camLerpSpeed` | float | 2 | Speed at which the camera lerps from the pre-teleport position to the new position. |
| `satanDamage` | int | 50 | Damage dealt to the Satan miniboss on a telefrag (regular enemies are one-shot). |
| `jumpYI` | float | 120 | Vertical velocity applied when teleporting while holding up. |
| `teleportSound` | AudioClip | sourced from bro |  |

## Animation defaults

No animation fields are set in this preset's constructor. The [[common defaults|Common-Ability-Options#animation-all-abilities]] apply.
