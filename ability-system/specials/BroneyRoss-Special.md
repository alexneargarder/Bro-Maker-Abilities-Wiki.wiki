- **Source bro:** Broney Ross
- **Preset for JSON:** `"BroneyRoss"`

## JSON

Minimum configuration, all defaults:

```json
{
  "special": {
    "preset": "BroneyRoss"
  }
}
```

With overrides:

```json
{
  "special": {
    "preset": "BroneyRoss",
    "grenadeName": "Grenade",
    "grenadeCount": 5
  }
}
```

## Fields

[[All common ability options|Common-Ability-Options]] are supported. Fields unique to this preset:

| Field | Type | Default | Purpose |
|-------|------|---------|---------|
| `grenadeName` | string | `"Sticky"` | Name of the grenade prefab thrown during the special. |
| `grenadeCount` | int | 3 | Number of grenades thrown per special activation. |

## Animation defaults

| Field | Default |
|-------|---------|
| `animationRow` | 5 |
| `animationColumn` | 17 |
| `animationFrameCount` | 8 |
| `triggerFrame` | 4 |
| `spawnOffsetX` | 8 |
| `spawnOffsetY` | 8 |
