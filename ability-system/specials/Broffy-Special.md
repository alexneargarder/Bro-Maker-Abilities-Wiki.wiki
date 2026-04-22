- **Source bro:** Broffy
- **Preset for JSON:** `"Broffy"`

## JSON

Minimum configuration, all defaults:

```json
{
  "special": {
    "preset": "Broffy"
  }
}
```

With overrides:

```json
{
  "special": {
    "preset": "Broffy",
    "throwForceX": 220,
    "throwForceY": 160
  }
}
```

## Fields

[[All common ability options|Common-Ability-Options]] including [[the grenade-throw shared fields|Common-Ability-Options#grenade-throw-shared-fields]] are supported. This preset adds no additional fields beyond those.

### Preset defaults

| Field | Value |
|-------|-------|
| `grenadeName` | `"HolyWater"` |
| `triggerSpecialEvent` | `false` |

## Animation defaults

| Field | Default |
|-------|---------|
| `animationColumn` | 17 |
| `animationRow` | 5 |
| `animationFrameCount` | 8 |
| `triggerFrame` | 4 |
| `spawnOffsetX` | 8 |
| `spawnOffsetY` | 8 |
