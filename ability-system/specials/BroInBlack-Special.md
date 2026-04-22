- **Source bro:** Bro in Black
- **Preset for JSON:** `"BroInBlack"`

## JSON

Minimum configuration, all defaults:

```json
{
  "special": {
    "preset": "BroInBlack"
  }
}
```

With overrides:

```json
{
  "special": {
    "preset": "BroInBlack",
    "specialSoundVolume": 0.5
  }
}
```

## Fields

[[All common ability options|Common-Ability-Options]] are supported. Fields unique to this preset:

| Field | Type | Default | Purpose |
|-------|------|---------|---------|
| `specialSoundVolume` | float | 0.3 | Volume of the neuralizer activation sound. |

## Animation defaults

| Field | Default |
|-------|---------|
| `animationRow` | 5 |
| `animationColumn` | 17 |
| `animationFrameCount` | 8 |
| `triggerFrame` | 4 |
