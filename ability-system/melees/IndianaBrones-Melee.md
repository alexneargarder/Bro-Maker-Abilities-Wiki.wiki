- **Source bro:** Indiana Brones
- **Preset for JSON:** `"IndianaBrones"`

## JSON

Minimum configuration, all defaults:

```json
{
  "melee": {
    "preset": "IndianaBrones"
  }
}
```

With overrides:

```json
{
  "melee": {
    "preset": "IndianaBrones",
    "damage": 10,
    "wallHitVolume": 0.4
  }
}
```

## Fields

[[All common ability options|Common-Ability-Options]] are supported. Fields unique to this preset:

| Field | Type | Default | Purpose |
|-------|------|---------|---------|
| `wallHitVolume` | float | 0.2 |  |
| `wallHitSounds` | AudioClip[] | from Indiana Brones prefab |  |
| `specialAttackSounds` | AudioClip[] | from Indiana Brones prefab |  |

## Animation defaults

| Field | Default |
|-------|---------|
| `frameRate` | 0.03334 |
| `hitRangeX` | 14 |
| `hitRangeY` | 24 |
| `knockbackX` | 170 |
| `knockbackY` | 300 |
