- **Source bro:** Bronan the Brobarian
- **Preset for JSON:** `"BronanTheBrobarian"`

## JSON

Minimum configuration, all defaults:

```json
{
  "melee": {
    "preset": "BronanTheBrobarian"
  }
}
```

With overrides:

```json
{
  "melee": {
    "preset": "BronanTheBrobarian",
    "upperCutDamage": 6,
    "smashExplodeRange": 80,
    "smashAnimationRow": 11
  }
}
```

## Fields

[[All common ability options|Common-Ability-Options]] are supported. Fields unique to this preset:

### SmashMelee base fields

| Field | Type | Default | Purpose |
|-------|------|---------|---------|
| `upperCutDamage` | int | 4 | Damage dealt by the ground uppercut. |
| `upperCutXI` | float | 10 | Horizontal impulse applied to the target on uppercut hit. |
| `upperCutYI` | float | 750 | Vertical impulse applied to the target on uppercut hit. |
| `smashExplodeRange` | float | 64 | Horizontal radius of the explosion triggered on landing the aerial smash. |
| `smashExplodeHeight` | float | 20 | Vertical radius of the explosion triggered on landing the aerial smash. |
| `smashExplodeXI` | float | 300 | Horizontal impulse of the smash landing explosion. |
| `smashExplodeYI` | float | 240 | Vertical impulse of the smash landing explosion. |
| `smashGroundDamageRange` | float | 25 | Radius of the ground damage ring on smash landing. |
| `smashGroundWaveSize` | float | 80 | Radius of the ground-wave visual effect on smash landing. |
| `smashAnimationRow` | int | 11 | Sprite sheet row used for the aerial smash animation. |
| `alternateMeleeMissSounds` | AudioClip[] | Bronan's alternate miss sounds |  |
| `alternateMeleeHitSounds2` | AudioClip[] | null |  |
| `special3Sounds` | AudioClip[] | Bronan's special3 sounds |  |

### BronanMelee own fields

_BronanMelee adds no additional JSON-settable fields beyond SmashMelee._

## Animation defaults

| Field | Default |
|-------|---------|
| `animationColumn` | 24 |
