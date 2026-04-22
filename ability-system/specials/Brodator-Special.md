- **Source bro:** The Brodator
- **Preset for JSON:** `"Brodator"`

## JSON

Minimum configuration, all defaults:

```json
{
  "special": {
    "preset": "Brodator"
  }
}
```

With overrides:

```json
{
  "special": {
    "preset": "Brodator",
    "stealthModeDuration": 6,
    "bulletSpeed": 900,
    "lockOnSpeed": 10
  }
}
```

## Fields

[[All common ability options|Common-Ability-Options]] are supported. Fields unique to this preset:

| Field | Type | Default | Purpose |
|-------|------|---------|---------|
| `stealthModeDuration` | float | 4 |  |
| `scanRange` | float | 250 | Radius of the pulse scan that detects enemies, in world units. |
| `maxPulseTime` | float | 3.3 | Maximum seconds a pulse scan runs before the next pulse begins. |
| `emptyPulseTime` | float | 1.3 | Seconds after which a pulse ends early if no targets are found. |
| `fireCoolDownDuration` | float | 0.5 | Seconds between successive shoulder cannon shots. |
| `lockOnSpeed` | float | 6 | Rate at which the shoulder cannon locks on to a target (higher is faster). |
| `bulletSpeed` | float | 700 | Speed of the shoulder cannon projectile. |
| `cloakingSoundVolume` | float | 0.3 | Playback volume for the cloaking sound. |
| `cannonSoundVolume` | float | 1 | Playback volume for the shoulder cannon firing sound. |
| `glitchFrameRate` | float | 0.025 |  |
| `selfDestructSound` | AudioClip | sourced from bro |  |
| `hudSpecialCountDownMaterials` | Material[] | sourced from bro |  |
| `cloakingSound` | AudioClip | sourced from bro |  |
| `lazerCannonSound` | AudioClip | sourced from bro |  |

## Animation defaults

The constructor sets no animation fields. The animation row, column, frameCount, and frameRate all use [[common defaults|Common-Ability-Options#animation-all-abilities]].
