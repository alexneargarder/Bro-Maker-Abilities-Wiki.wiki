- **Source bro:** The Brocketeer
- **Preset for JSON:** `"Brocketeer"`

## JSON

Minimum configuration, all defaults:

```json
{
  "melee": {
    "preset": "Brocketeer"
  }
}
```

With overrides:

```json
{
  "melee": {
    "preset": "Brocketeer",
    "jetpackThrustForce": 250,
    "jetpackHitYBoost": 100,
    "damage": 12
  }
}
```

## Fields

[[All common ability options|Common-Ability-Options]] are supported. Fields unique to this preset:

| Field | Type | Default | Purpose |
|-------|------|---------|---------|
| `jetpackThrustForce` | float | 200 | Horizontal blast force applied each frame while the jetpack punch is in flight. |
| `doorKickForce` | float | 50 | Force used when kicking doors during the jetpack punch. |
| `jetpackHitYBoost` | float | 80 | Y velocity added to the bro on jetpack punch hit or terrain hit. |
| `jetpackHitXBlast` | float | -90 | Horizontal blast impulse applied to the bro on jetpack punch hit or terrain hit. |

## Animation defaults

| Field | Default |
|-------|---------|
| `animationRow` | 9 |
| `animationColumn` | 25 |
| `hitFrame` | 3 |
| `endFrame` | 7 |
| `damage` | 10 |
| `knockbackX` | 600 |
| `knockbackY` | 250 |
| `terrainDamage` | 10 |
