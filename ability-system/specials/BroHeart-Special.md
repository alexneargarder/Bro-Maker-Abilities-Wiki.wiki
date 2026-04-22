- **Source bro:** Bro Heart
- **Preset for JSON:** `"BroHeart"`

## JSON

Minimum configuration, all defaults:

```json
{
  "special": {
    "preset": "BroHeart"
  }
}
```

With overrides:

```json
{
  "special": {
    "preset": "BroHeart",
    "heroBoostDuration": 8,
    "specialDuration": 9,
    "maxScareRadius": 128
  }
}
```

## Fields

[[All common ability options|Common-Ability-Options]] are supported. Fields unique to this preset:

| Field | Type | Default | Purpose |
|-------|------|---------|---------|
| `heroBoostDuration` | float | 5 | Duration in seconds of the hero-boost applied to all allies on activation. |
| `specialDuration` | float | 6.7 | Total duration in seconds of the freedom cry effect. |
| `initialScareRadius` | float | 24 | Starting radius of the enemy panic wave. |
| `maxScareRadius` | float | 96 | Maximum radius the panic wave can grow to. |
| `scareInterval` | float | 0.0667 | Time in seconds between successive panic pulses. |
| `scareRadiusGrowth` | float | 4 | Radius growth per pulse while expanding. |
| `scareRadiusShrinkThreshold` | float | 2 | Remaining special time at which the panic radius starts shrinking instead of growing. |
| `shrinkRadius` | float | 32 | Target radius the panic wave shrinks toward during the wind-down phase. |
| `trailInterval` | float | 0.1 | Time in seconds between each freedom-bubble trail effect instance. |
| `audioVolume` | float | 0.45 | Volume of the looping freedom cry audio source. |
| `audioPitch` | float | 0.87 | Pitch of the looping freedom cry audio source. |
| `attack4SoundVolume` | float | 0.33 | Volume of the post-special wind-down sound. |
| `attack4SoundPitch` | float | 0.9 | Pitch of the post-special wind-down sound. |
| `attack4SoundTime` | float | 1.7 | Time before the end of the special at which the wind-down sound plays. |
| `bubbleLife` | float | 4 | Lifetime in seconds of the freedom bubble. |
| `attack4Sounds` | string[] | sourced from bro | Wind-down sounds played near the end of the special. |
| `special3Sounds` | string[] | sourced from bro | Freedom cry audio clips looped during the special. |

## Animation defaults

| Field | Default |
|-------|---------|
| `animationRow` | 5 |
| `animationColumn` | 17 |
| `animationFrameCount` | 8 |
| `triggerFrame` | 4 |
