- **Source bro:** Bro Ceasar
- **Preset for JSON:** `"BroCeasar"`

## JSON

Minimum configuration, all defaults:

```json
{
  "special": {
    "preset": "BroCeasar"
  }
}
```

With overrides:

```json
{
  "special": {
    "preset": "BroCeasar",
    "shockwaveFireRate": 0.05,
    "shockwaveRange": 120,
    "lethal": false
  }
}
```

## Fields

[[All common ability options|Common-Ability-Options]] including [[the shockwave shared fields|Common-Ability-Options#shockwave-shared-fields]] are supported. Fields unique to this preset:

| Field | Type | Default | Purpose |
|-------|------|---------|---------|
| `shockwaveProjectile` | Projectile | sourced from bro | Projectile fired backward during the shockwave dash; its recoil thrusts the bro forward. |
| `shockwaveBulletShell` | Shrapnel | sourced from bro | Shell casing shrapnel spawned at each shockwave bullet. |
| `shockwaveAttackSounds` | string[] | sourced from bro | Sounds played as each shockwave bullet fires. |
| `shockwaveFireRate` | float | 0.033 | Seconds between consecutive shockwave bullets. |

### Preset defaults

| Field | Value |
|-------|-------|
| `lethal` | `false` |

## Animation defaults

| Field | Default |
|-------|---------|
| `animationRow` | 8 |
