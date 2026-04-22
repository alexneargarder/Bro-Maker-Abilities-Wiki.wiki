Hold the jump button in mid-air to hover with a jetpack.

- **Source bro:** The Brocketeer
- **Preset for JSON:** `"Brocketeer"`

## JSON

Minimum configuration, all defaults:

```json
{
  "passives": [
    {
      "preset": "Brocketeer"
    }
  ]
}
```

With overrides:

```json
{
  "passives": [
    {
      "preset": "Brocketeer",
      "hoverDuration": 3,
      "enableBlastOffExplosion": false
    }
  ]
}
```

## Fields

[[All common ability options|Common-Ability-Options]] are supported. Fields unique to this preset:

| Field | Type | Default | Purpose |
|-------|------|---------|---------|
| `hoverDuration` | float | 2.2 |  |
| `defaultHoverForce` | float | 0.09 |  |
| `hoverSinForce` | float | 0.08 |  |
| `hoverSinStart` | float | 20 |  |
| `hoverSinSpeed` | float | 12 |  |
| `jetPackRate` | float | 0.04 |  |
| `blastOffYBoost` | float | 100 | Upward velocity impulse added on takeoff. |
| `suspendedAirdashDelay` | float | 0 | Fallback grace period in seconds after an airdash during which the jetpack may still fire despite `airdashTime > 0`. Used only when the bro has no `TheBrocketeerSpecial`; when a `TheBrocketeerSpecial` is present on the same bro, its live dive-countdown timer overrides this field. |
| `enableBlastOffExplosion` | bool | true | When true, takeoff spawns a FlameWallExplosion at the bro's feet. |
| `jetpackSideDirection` | Vector3 | (160, -330, 0) |  |
| `jetpackDownDirection` | Vector3 | (0, -370, 0) |  |
| `jetpackLiftSound` | string | sourced from bro |  |

## Animation defaults

This preset doesn't set its own animation values, so the [[common passive defaults|Common-Ability-Options#animation-all-abilities]] apply.
