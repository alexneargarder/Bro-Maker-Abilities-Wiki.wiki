- **Source bro:** Cherry Broling
- **Preset for JSON:** `"CherryBroling"`

## JSON

Minimum configuration, all defaults:

```json
{
  "melee": {
    "preset": "CherryBroling"
  }
}
```

With overrides:

```json
{
  "melee": {
    "preset": "CherryBroling",
    "enableSomersault": false,
    "damage": 10
  }
}
```

## Fields

[[All common ability options|Common-Ability-Options]] are supported. Fields unique to this preset:

| Field | Type | Default | Purpose |
|-------|------|---------|---------|
| `alternateMeleeHitSounds2` | AudioClip[] | from Cherry Broling prefab |  |
| `alternateMeleeMissSounds` | AudioClip[] | from Cherry Broling prefab |  |
| `enableSomersault` | bool | true | Whether a successful kick triggers the airborne somersault animation. |
| `somersaultAnimationRow` | int | 8 | Sprite sheet row for the somersault animation. |
| `somersaultAnimationColumn` | int | 0 | Starting column of the somersault animation. |
| `somersaultFrameCount` | int | 11 | Number of somersault animation frames played. |
| `somersaultFrameRate` | float | 0.04 | Seconds per somersault frame. |

## Animation defaults

| Field | Default |
|-------|---------|
| `animationRow` | 9 |
| `animationColumn` | 18 |
| `frameRate` | 0.0167 |
| `restartFrame` | 3 |
