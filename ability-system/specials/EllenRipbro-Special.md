- **Source bro:** Ellen Ripbro
- **Preset for JSON:** `"EllenRipbro"`

## JSON

Minimum configuration, all defaults:

```json
{
  "special": {
    "preset": "EllenRipbro"
  }
}
```

With overrides:

```json
{
  "special": {
    "preset": "EllenRipbro",
    "ammoDecrementDelay": 0.4
  }
}
```

## Fields

[[All common ability options|Common-Ability-Options]] are supported. Fields unique to this preset:

| Field | Type | Default | Purpose |
|-------|------|---------|---------|
| `ammoDecrementDelay` | float | 0.2 | Delay in seconds after the flame wave is spawned before ammo is decremented. |

## Animation defaults

| Field | Default |
|-------|---------|
| `animationRow` | 7 |
| `spawnOffsetX` | 5 |
| `spawnOffsetY` | 9 |
