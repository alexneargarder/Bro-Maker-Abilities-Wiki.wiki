- **Source bro:** The Brolander
- **Preset for JSON:** `"TheBrolander"`

## JSON

Minimum configuration, all defaults:

```json
{
  "special": {
    "preset": "TheBrolander"
  }
}
```

With overrides:

```json
{
  "special": {
    "preset": "TheBrolander",
    "zapRange": 150,
    "immortalDeathDuration": 3.5,
    "enemiesSlainPerPowerValue": 3
  }
}
```

## Fields

[[All common ability options|Common-Ability-Options]] are supported. Fields unique to this preset:

| Field | Type | Default | Purpose |
|-------|------|---------|---------|
| `loopColumn` | int | 7 |  |
| `zapRange` | int | 100 |  |
| `maxSpecialAmmo` | int | 5 |  |
| `enemiesSlainPerPowerValue` | int | 5 |  |
| `immortalDeathDuration` | float | 2.6 | Seconds the bro lingers as "immortal dead" before auto-resurrecting. |

## Animation defaults

| Field | Default |
|-------|---------|
| `animationRow` | 11 |
| `animationColumn` | 0 |
