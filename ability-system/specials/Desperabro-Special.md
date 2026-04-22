- **Source bro:** Desperabro
- **Preset for JSON:** `"Desperabro"`

## JSON

Minimum configuration, all defaults:

```json
{
  "special": {
    "preset": "Desperabro"
  }
}
```

With overrides:

```json
{
  "special": {
    "preset": "Desperabro",
    "blindRange": 256,
    "blindDuration": 12,
    "serenadeAutoFinishTime": 6
  }
}
```

## Fields

[[All common ability options|Common-Ability-Options]] are supported. Fields unique to this preset:

| Field | Type | Default | Purpose |
|-------|------|---------|---------|
| `blindRange` | float | 200 | Radius within which enemies are blinded when the serenade ends. |
| `blindDuration` | float | 9 | Duration in seconds of the blindness applied to affected enemies. |
| `shockWaveRange` | float | 64 | Radius of the shockwave explosion released at the end of the serenade. |
| `danceRange` | float | 200 | Horizontal radius within which enemies are forced to dance during the serenade. |
| `danceYRange` | float | 64 | Vertical radius within which enemies are forced to dance during the serenade. |
| `danceDuration` | float | 0.2 | Duration of each forced dance burst applied to nearby enemies. |
| `danceInterval` | float | 0.0334 | Time in seconds between successive dance pulses. |
| `serenadeAutoFinishTime` | float | 4.2 | Time in seconds after which the serenade automatically triggers the shockwave if not manually ended. |
| `special4Sounds` | string[] | sourced from bro | Guitar serenade audio clips played during the special. |

## Animation defaults

No animation fields are set in this preset's constructor. The [[common defaults|Common-Ability-Options#animation-all-abilities]] apply.
