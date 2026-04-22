- **Source bro:** Tank Bro
- **Preset for JSON:** `"TankBro"`

## JSON

Minimum configuration, all defaults:

```json
{
  "melee": {
    "preset": "TankBro"
  }
}
```

With overrides:

```json
{
  "melee": {
    "preset": "TankBro",
    "tankBroUpperCutYI": 700,
    "smashExplodeRange": 60,
    "smashGroundWaveSize": 100
  }
}
```

## Fields

[[All common ability options|Common-Ability-Options]] are supported. Fields unique to this preset:

### Fields inherited from SmashMelee (defaults shown are TankBro's values)

| Field | Type | Default | Purpose |
|-------|------|---------|---------|
| `upperCutDamage` | int | 4 | Damage dealt by the ground uppercut. |
| `upperCutXI` | float | 10 | Horizontal impulse applied to the target on uppercut hit. |
| `upperCutYI` | float | 750 | Vertical impulse applied to the target on uppercut hit. |
| `smashExplodeRange` | float | 48 | Horizontal radius of the explosion triggered on landing the aerial smash. |
| `smashExplodeHeight` | float | 12 | Vertical radius of the explosion triggered on landing the aerial smash. |
| `smashExplodeXI` | float | 300 | Horizontal impulse of the smash landing explosion. |
| `smashExplodeYI` | float | 240 | Vertical impulse of the smash landing explosion. |
| `smashGroundDamageRange` | float | 25 | Radius of the ground damage ring on smash landing. |
| `smashGroundWaveSize` | float | 128 | Radius of the ground-wave visual effect on smash landing. |
| `smashAnimationRow` | int | 11 | Sprite sheet row used for the aerial smash animation. |
| `alternateMeleeHitSounds2` | AudioClip[] | sourced from bro |  |
| `special3Sounds` | AudioClip[] | sourced from bro |  |

### TankBroMelee own fields

| Field | Type | Default | Purpose |
|-------|------|---------|---------|
| `tankBroUpperCutXI` | float | 50 | Horizontal impulse applied to the target on TankBro's uppercut hit. |
| `tankBroUpperCutYI` | float | 550 | Vertical impulse applied to the target on TankBro's uppercut hit. |

## Animation defaults

| Field | Default |
|-------|---------|
| `animationColumn` | 24 |
