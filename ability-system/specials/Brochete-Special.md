- **Source bro:** Brochete
- **Preset for JSON:** `"Brochete"`

## JSON

Minimum configuration, all defaults:

```json
{
  "special": {
    "preset": "Brochete"
  }
}
```

With overrides:

```json
{
  "special": {
    "preset": "Brochete",
    "knifeSprayCount": 8,
    "knifeSpraySpeed": 480,
    "sprayAngleOffset": -10
  }
}
```

## Fields

[[All common ability options|Common-Ability-Options]] are supported. Fields unique to this preset:

| Field | Type | Default | Purpose |
|-------|------|---------|---------|
| `projectileName` | string | `"MacheteSpray"` | Name of the projectile prefab to load for each thrown machete. |
| `knifeSpraySpeed` | float | 400 |  |
| `knifeSprayCount` | int | 6 |  |
| `throwSoundVolume` | float | 0.44 | Volume of the throw sound played for each fired machete. |
| `sprayAngleOffset` | float | -13.25 | Angular offset applied to the base spray direction. |
| `sprayAngleStep1` | float | 7.5 | Angle step applied per group-of-three shots within the spray. |
| `sprayAngleStep2` | float | 2.5 | Angle step applied per group-of-six shots within the spray. |
| `angleLerpSpeed` | float | 0.33 | Lerp speed used to smooth the spray angle toward the target direction each shot. |
| `upDiagonalColumn` | int | 4 |  |
| `upColumn` | int | 8 |  |
| `downDiagonalColumn` | int | 12 |  |
| `downColumn` | int | 16 |  |

## Animation defaults

| Field | Default |
|-------|---------|
| `animationRow` | 8 |
| `animationColumn` | 0 |
