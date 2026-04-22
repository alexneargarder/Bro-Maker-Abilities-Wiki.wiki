- **Source bro:** Bro Hard
- **Preset for JSON:** `"BroHard"`

## JSON

Minimum configuration, all defaults:

```json
{
  "special": {
    "preset": "BroHard"
  }
}
```

With overrides:

```json
{
  "special": {
    "preset": "BroHard",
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
| `grenadeName` | `"FlashBang"` |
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
