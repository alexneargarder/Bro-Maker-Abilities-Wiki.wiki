- **Source bro:** Demolition Bro
- **Preset for JSON:** `"DemolitionBro"`

## JSON

Minimum configuration, all defaults:

```json
{
  "special": {
    "preset": "DemolitionBro"
  }
}
```

With overrides:

```json
{
  "special": {
    "preset": "DemolitionBro",
    "throwForceX": 250,
    "throwForceY": 180
  }
}
```

## Fields

[[All common ability options|Common-Ability-Options]] including [[the grenade-throw shared fields|Common-Ability-Options#grenade-throw-shared-fields]] are supported. Fields unique to this preset:

None. This preset has no additional fields beyond the grenade-throw shared fields.

### Preset defaults

`grenadeName` defaults to `"Freeze"`.

## Animation defaults

| Field | Default |
|-------|---------|
| `animationRow` | 5 |
| `animationColumn` | 17 |
| `animationFrameCount` | 8 |
| `triggerFrame` | 4 |
