- **Source bro:** Double Bro Seven
- **Preset for JSON:** `"DoubleBroSeven"`

## JSON

Minimum configuration, all defaults:

```json
{
  "special": {
    "preset": "DoubleBroSeven"
  }
}
```

With overrides:

```json
{
  "special": {
    "preset": "DoubleBroSeven",
    "balaclavaTimeDuration": 8,
    "jetPackFuelDuration": 1.2,
    "overflowMode": "Clamp"
  }
}
```

## Fields

[[All common ability options|Common-Ability-Options]] are supported. Fields unique to this preset:

| Field | Type | Default | Purpose |
|-------|------|---------|---------|
| `overflowMode` | SpecialOverflowMode | `Wrap` | Controls which gadget type is selected when `SpecialAmmo` falls outside the 1-5 gadget range. Values: `Wrap`, `Clamp`, `Fallback`, `Skip`. |
| `overflowSpecialType` | string | `"TearGas"` | Gadget name used when `overflowMode` is `Fallback` and parsing fails. |
| `balaclavaTimeDuration` | float | 5 | Duration in seconds of the balaclava stealth mode. |
| `jetPackFuelDuration` | float | 0.8 | Duration in seconds of the jetpack fuel after activation. |
| `startLaserAngle` | float | 265 |  |
| `endLaserAngle` | float | 120 |  |
| `laserStepM` | float | 0.33 | Angular step in degrees per raycast iteration while sweeping the laser. |
| `minSquareLaserDist` | float | 5 |  |
| `laserAngleSpeed` | float | 120 |  |
| `laserAngleAcceleration` | float | 80 |  |
| `laserVolume` | float | 0.25 |  |
| `martiniGrenadeName` | string | `"MartiniGlass"` | Name of the martini glass grenade prefab. |
| `tearGasGrenadeName` | string | `"TearGas"` | Name of the tear gas grenade prefab. |
| `martiniRow` | int | 7 |  |
| `jetpackRow` | int | 8 |  |
| `laserRow` | int | 8 |  |
| `balaclavaRow` | int | 8 |  |
| `balaclavaRemoveRow` | int | 8 |  |
| `jetpackSpriteColumn` | int | 14 |  |
| `balaclavaColumn` | int | 26 |  |
| `special3Sounds` | string[] | sourced from bro | Sounds played when activating the jetpack gadget. |
| `special2Sounds` | string[] | sourced from bro | Sounds played when activating the laser wristwatch gadget. |
| `attack3Sounds` | string[] | sourced from bro | Sounds played when the jetpack fires its liftoff blast. |
| `attack2Sounds` | string[] | sourced from bro | Sounds played during the martini-drinking animation. |
| `attack4Sounds` | string[] | sourced from bro | Sounds played when equipping and removing the balaclava. |

## Animation defaults

No animation fields are set in this preset's constructor. The [[common defaults|Common-Ability-Options#animation-all-abilities]] apply. Each gadget uses its own row field (`martiniRow`, `jetpackRow`, etc.) in place of the shared `animationRow`.
