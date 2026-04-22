- **Source bro:** Broniversal Soldier
- **Preset for JSON:** `"BroniversalSoldier"`

## JSON

Minimum configuration, all defaults:

```json
{
  "special": {
    "preset": "BroniversalSoldier"
  }
}
```

With overrides:

```json
{
  "special": {
    "preset": "BroniversalSoldier",
    "serumDuration": 9,
    "reviveRadius": 25,
    "overkillThreshold": 50
  }
}
```

## Fields

[[All common ability options|Common-Ability-Options]] are supported. Fields unique to this preset:

| Field | Type | Default | Purpose |
|-------|------|---------|---------|
| `serumDuration` | float | 6.5 |  |
| `deathGracePeriod` | float | 0.66 |  |
| `reviveRadius` | float | 15 | Radius within which dead allies are revived while serum frenzy is active. |
| `reviveInterval` | float | 0.1 | Time in seconds between each revive pulse during serum frenzy. |
| `reviveSoundVolume` | float | 0.6 | Volume of the revive sound played on each pulse. |
| `overkillThreshold` | int | 35 | Cumulative damage received after death that ends the serum frenzy early. |
| `special4Sounds` | string[] | sourced from bro | Sound played when the serum is activated. |
| `reviveClips` | string[] | sourced from bro |  |

## Animation defaults

No animation fields are set in this preset's constructor. The [[common defaults|Common-Ability-Options#animation-all-abilities]] apply.
