- **Source bro:** Tank Bro
- **Preset for JSON:** `"TankBro"`

## JSON

Minimum configuration, all defaults:

```json
{
  "special": {
    "preset": "TankBro"
  }
}
```

With overrides:

```json
{
  "special": {
    "preset": "TankBro",
    "throwForceX": 250,
    "throwForceY": 200
  }
}
```

## Fields

[[All common ability options|Common-Ability-Options]] including [[the grenade-throw shared fields|Common-Ability-Options#grenade-throw-shared-fields]] are supported. Fields unique to this preset:

| Field | Type | Default | Purpose |
|-------|------|---------|---------|
| `whistle` | AudioClip | sourced from bro |  |

### Preset defaults

| Field | Default |
|-------|---------|
| `grenadeName` | `"SummonTank"` |

## Animation defaults

| Field | Default |
|-------|---------|
| `animationColumn` | 17 |
| `animationRow` | 5 |
| `animationFrameCount` | 8 |
| `triggerFrame` | 4 |
