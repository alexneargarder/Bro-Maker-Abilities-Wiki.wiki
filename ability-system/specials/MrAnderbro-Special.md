- **Source bro:** Mr. Anderbro
- **Preset for JSON:** `"MrAnderbro"`

## JSON

Minimum configuration, all defaults:

```json
{
  "special": {
    "preset": "MrAnderbro"
  }
}
```

With overrides:

```json
{
  "special": {
    "preset": "MrAnderbro",
    "zoneCooldown": 0.5,
    "invulnerableOnUse": 0.4
  }
}
```

## Fields

[[All common ability options|Common-Ability-Options]] are supported. Fields unique to this preset:

| Field | Type | Default | Purpose |
|-------|------|---------|---------|
| `zoneCooldown` | float | 0.33 | Minimum seconds between successive zone placements. |
| `invulnerableOnUse` | float | 0.2 | Seconds of invulnerability granted on each use. |

## Animation defaults

| Field | Default |
|-------|---------|
| `animationRow` | 1 |
