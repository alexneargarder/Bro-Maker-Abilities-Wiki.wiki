- **Source bro:** Bro Dredd
- **Preset for JSON:** `"BroDredd"`

## JSON

Minimum configuration, all defaults:

```json
{
  "melee": {
    "preset": "BroDredd"
  }
}
```

With overrides:

```json
{
  "melee": {
    "preset": "BroDredd",
    "damage": 2,
    "alternateMeleeHitSounds2": "sounds/my_shock.wav"
  }
}
```

## Fields

[[All common ability options|Common-Ability-Options]] are supported. Fields unique to this preset:

| Field | Type | Default | Purpose |
|-------|------|---------|---------|
| `alternateMeleeHitSounds2` | AudioClip[] | from Bro Dredd prefab |  |

## Animation defaults

| Field | Default |
|-------|---------|
| `animationRow` | 9 |
| `restartFrame` | 0 |
