- **Source bro:** Brodell Walker
- **Preset for JSON:** `"BrodellWalker"`

## JSON

Minimum configuration, all defaults:

```json
{
  "special": {
    "preset": "BrodellWalker"
  }
}
```

With overrides:

```json
{
  "special": {
    "preset": "BrodellWalker",
    "throwForceX": 250,
    "throwForceY": 180
  }
}
```

## Fields

[[All common ability options|Common-Ability-Options]] including [[the grenade-throw shared fields|Common-Ability-Options#grenade-throw-shared-fields]] are supported. This preset adds no additional fields beyond those.

### Preset defaults

| Field | Value |
|-------|-------|
| `grenadeName` | `"AirStrike"` |
| `triggerSpecialEvent` | `true` |

## Animation defaults

| Field | Default |
|-------|---------|
| `animationColumn` | 17 |
| `animationRow` | 5 |
| `animationFrameCount` | 8 |
| `triggerFrame` | 4 |
| `spawnOffsetX` | 8 |
| `spawnOffsetY` | 8 |
