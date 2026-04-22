- **Source bro:** Snake Broskin
- **Preset for JSON:** `"SnakeBroskin"`

## JSON

Minimum configuration, all defaults:

```json
{
  "special": {
    "preset": "SnakeBroskin"
  }
}
```

With overrides:

```json
{
  "special": {
    "preset": "SnakeBroskin",
    "fadeToHoloDuration": 0.5,
    "teleportExplosionDamage": 30,
    "teleportExplosionRange": 24
  }
}
```

## Fields

[[All common ability options|Common-Ability-Options]] are supported. Fields unique to this preset:

| Field | Type | Default | Purpose |
|-------|------|---------|---------|
| `grenadeName` | string | `"Hologram"` | Name of the grenade prefab used as the hologram decoy. |
| `throwSoundVolume` | float | 0.4 | Playback volume for the hologram throw sound. |
| `teleportSoundVolume` | float | 0.4 | Playback volume for the teleport arrival sound. |
| `fadeToHoloDuration` | float | 0.75 | Seconds the bro spends fading out before teleporting to the hologram. |
| `teleportExplosionDamage` | int | 20 | Damage dealt to nearby enemies on teleport arrival. |
| `teleportExplosionRange` | float | 16 | Radius of the teleport arrival explosion, in world units. |
| `standingXOffset` | float | 8 | Horizontal offset from the bro's position when spawning the hologram standing. |
| `standingYOffset` | float | 8 | Vertical offset from the bro's position when spawning the hologram standing. |
| `standingThrowXI` | float | 200 | Horizontal throw velocity for the hologram when standing. |
| `standingThrowYI` | float | 150 | Vertical throw velocity for the hologram when standing. |
| `duckingXOffset` | float | 6 | Horizontal offset from the bro's position when spawning the hologram ducking. |
| `duckingYOffset` | float | 3 | Vertical offset from the bro's position when spawning the hologram ducking. |
| `duckingThrowXI` | float | 30 | Horizontal throw velocity for the hologram when ducking. |
| `duckingThrowYI` | float | 70 | Vertical throw velocity for the hologram when ducking. |
| `flipAnimationRow` | int | 11 | Sprite sheet row for the flip-off animation. |
| `flipAnimationColumn` | int | 25 | Starting sprite sheet column for the flip-off animation. |
| `flipAnimationFrameCount` | int | 5 | Number of frames in the flip-off animation. |
| `flipFrameRate` | float | 0.075 | Duration of each flip-off animation frame, in seconds. |
| `special2Sounds` | string[] | sourced from bro | Sound played on teleport arrival. |

## Animation defaults

The constructor sets no animation fields. The animation row, column, frameCount, and frameRate all use [[common defaults|Common-Ability-Options#animation-all-abilities]].
