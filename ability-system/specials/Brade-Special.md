- **Source bro:** Blade
- **Preset for JSON:** `"Brade"`

## JSON

Minimum configuration, all defaults:

```json
{
  "special": {
    "preset": "Brade"
  }
}
```

With overrides:

```json
{
  "special": {
    "preset": "Brade",
    "dashSpeed": 300,
    "dashDuration": 0.4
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
| `dashDamage` | int | 5 | Melee damage dealt to units hit during the dash. |
| `deflectRange` | float | 16 | Radius within which incoming projectiles are deflected during the dash. |
| `hitRange` | float | 10 | Radius used when checking for unit hits each dash tick. |
| `terrainDamageRange` | float | 24 | Radius used when damaging terrain during the dash. |
| `terrainDamage` | int | 3 | Damage dealt to terrain per dash tick. |
| `dashGunColumn` | int | 11 | Sprite sheet column for the gun sprite during the dash. |

## Animation defaults

| Field | Default |
|-------|---------|
| `animationColumn` | 23 |
| `frameRate` | 0.025 |
