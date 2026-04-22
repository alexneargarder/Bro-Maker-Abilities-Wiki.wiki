- **Source bro:** Broctor Death
- **Preset for JSON:** `"BroctorDeath"`

## JSON

Minimum configuration, all defaults:

```json
{
  "special": {
    "preset": "BroctorDeath"
  }
}
```

With overrides:

```json
{
  "special": {
    "preset": "BroctorDeath",
    "dashSpeed": 300,
    "dashDuration": 0.4,
    "impaleDamage": 8
  }
}
```

## Fields

[[All common ability options|Common-Ability-Options]] are supported. Fields unique to this preset:

| Field | Type | Default | Purpose |
|-------|------|---------|---------|
| `dashSpeed` | float | 240 | Horizontal speed during the dash. |
| `dashDuration` | float | 0.5 | How long the dash lasts in seconds. |
| `dashCooldown` | float | 0.55 | Minimum time between consecutive dashes. |
| `specialSoundVolume` | float | 0.7 | Volume of the dash initiation sound. |
| `deflectRange` | float | 16 | Radius within which incoming projectiles are deflected during the dash. |
| `terrainDamage` | int | 3 | Damage dealt to terrain per dash tick. |
| `impaleDamage` | float | 5 | Damage dealt to each impaled unit when unimpaled at the end of the dash. |
| `sliceVolume` | float | 0.7 |  |
| `special2Sounds` | string[] | sourced from bro |  |
| `chimneyFlipRow` | int | 7 |  |
| `chimneyFlipStartColumn` | int | 22 |  |
| `dashGunColumn` | int | 11 | Sprite sheet column for the gun sprite during the dash. |

## Animation defaults

| Field | Default |
|-------|---------|
| `animationColumn` | 23 |
