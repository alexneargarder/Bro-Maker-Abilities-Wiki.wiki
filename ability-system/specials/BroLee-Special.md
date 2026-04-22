- **Source bro:** Bro Lee
- **Preset for JSON:** `"BroLee"`

## JSON

Minimum configuration, all defaults:

```json
{
  "special": {
    "preset": "BroLee"
  }
}
```

With overrides:

```json
{
  "special": {
    "preset": "BroLee",
    "maxHits": 10,
    "enemySwordDamage": 7,
    "targetRange": 80
  }
}
```

## Fields

[[All common ability options|Common-Ability-Options]] are supported. Fields unique to this preset:

| Field | Type | Default | Purpose |
|-------|------|---------|---------|
| `maxHits` | int | 15 | Number of combo strikes before the special ends. |
| `enemySwordDamage` | int | 5 |  |
| `groundSwordDamage` | int | 1 |  |
| `specialSoundVolume` | float | 0.7 | Volume of the special activation sound. |
| `special4SoundVolume` | float | 0.5 | Volume of the special intro vocal sound. |
| `attackSoundVolume` | float | 0.6 | Volume of the per-swing sword sounds. |
| `special4Sounds` | string[] | sourced from bro | Intro vocal sound played when the special activates. |
| `special2Sounds` | string[] | sourced from bro | Slice impact sound played on a successful hit. |
| `attack2Sounds` | string[] | sourced from bro | Sound played when a strike hits terrain. |
| `attack3Sounds` | string[] | sourced from bro | Bruce Lee vocal played when launching each attack. |
| `attackForwardsStrikeFrame` | int | 3 | Animation frame index at which the forward strike deals damage. |
| `attackUpwardsStrikeFrame` | int | 2 | Animation frame index at which the upward strike deals damage. |
| `attackDownwardsStrikeFrame` | int | 3 | Animation frame index at which the downward strike deals damage. |
| `attackForwardsRow` | int | 8 |  |
| `attackUpwardsRow` | int | 10 |  |
| `attackDownwardsRow` | int | 11 |  |
| `targetRange` | float | 64 | Radius used when searching for the nearest enemy to home toward during a special combo. |

## Animation defaults

This preset sets no animation fields in its constructor. The base `SpecialAbility` defaults apply (`animationRow` 5, `animationColumn` 17, `animationFrameCount` 8, `frameRate` 0.0334, `triggerFrame` 4).
