- **Source bro:** Bronan
- **Preset for JSON:** `"Bronan"`

## JSON

Minimum configuration, all defaults:

```json
{
  "special": {
    "preset": "Bronan"
  }
}
```

With overrides:

```json
{
  "special": {
    "preset": "Bronan",
    "shockwaveRange": 192,
    "jumpForceNormal": 250
  }
}
```

## Fields

[[All common ability options|Common-Ability-Options]] including [[the shockwave shared fields|Common-Ability-Options#shockwave-shared-fields]] are supported. Fields unique to this preset:

None. `Bronan` sets `lethal = true` in its constructor but exposes no additional fields beyond the shockwave shared fields.

## Animation defaults

| Field | Default |
|-------|---------|
| `animationRow` | 8 |
