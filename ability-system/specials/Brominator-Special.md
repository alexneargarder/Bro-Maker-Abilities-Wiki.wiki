- **Source bro:** Brominator
- **Preset for JSON:** `"Brominator"`

## JSON

Minimum configuration, all defaults:

```json
{
  "special": {
    "preset": "Brominator"
  }
}
```

With overrides:

```json
{
  "special": {
    "preset": "Brominator",
    "normalDuration": 7.0,
    "speedMultiplier": 0.6,
    "knockbackAbsorption": 0.05
  }
}
```

## Fields

[[All common ability options|Common-Ability-Options]] are supported. Fields unique to this preset:

| Field | Type | Default | Purpose |
|-------|------|---------|---------|
| `normalDuration` | float | 5.5 | Duration of metal mode in standard campaign levels. |
| `deathMatchDuration` | float | 4.5 | Duration of metal mode in deathmatch. |
| `procGenDuration` | float | 2 | Duration of metal mode in proc-gen levels. |
| `speedMultiplier` | float | 0.7 | Speed multiplier applied while in metal mode. |
| `knockbackAbsorption` | float | 0.1 | Fraction of incoming knockback force absorbed while in metal mode. |
| `endInvulnerableTime` | float | 0.5 | Duration of the invulnerability window granted when metal mode ends. |
| `brominatorModeSpeedBlastClamp` | float | 0.12 | Maximum xIBlast clamp fraction of speed while in metal mode. |
| `normalSpeedBlastClamp` | float | 1.6 | Maximum xIBlast clamp fraction of speed in normal mode. |

## Animation defaults

This preset sets no animation fields in its constructor. The base `SpecialAbility` defaults apply (`animationRow` 5, `animationColumn` 17, `animationFrameCount` 8, `frameRate` 0.0334, `triggerFrame` 4).
