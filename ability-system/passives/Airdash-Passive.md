Dash in a direction while airborne.

Two presets share this reference page: `MrAnderbro` and `BroLee`. They share the same underlying ability behavior with different field values and animation handling.

The `MrAnderbro` and `BroLee` passives conflict with each other. Listing both attaches only the first; the second is skipped with a warning. Override with `"allowConflict": true` on one of them if needed.

## MrAnderbro

- **Source bro:** Mr. Anderbro
- **Preset for JSON:** `"MrAnderbro"`

### JSON

Minimum configuration, all defaults:

```json
{
  "passives": [
    {
      "preset": "MrAnderbro"
    }
  ]
}
```

With overrides:

```json
{
  "passives": [
    {
      "preset": "MrAnderbro",
      "airdashMaxTime": 0.4,
      "defaultAirdashDelay": 0.2
    }
  ]
}
```

### Fields

[[All common ability options|Common-Ability-Options]] are supported. Airdash-specific fields:

| Field | Type | Default | Purpose |
|-------|------|---------|---------|
| `defaultAirdashDelay` | float | 0.15 |  |
| `airdashMaxTime` | float | 0.3 |  |

### Animation defaults

| Field | Default |
|-------|---------|
| `animationRow` | 8 |
| `frameRate` | 0.066 |

## BroLee

- **Source bro:** Bro Lee
- **Preset for JSON:** `"BroLee"`

### JSON

Minimum configuration, all defaults:

```json
{
  "passives": [
    {
      "preset": "BroLee"
    }
  ]
}
```

With overrides:

```json
{
  "passives": [
    {
      "preset": "BroLee",
      "airdashMaxTime": 0.3,
      "upDashTimeMultiplier": 0.7
    }
  ]
}
```

### Fields

[[All common ability options|Common-Ability-Options]] are supported. Airdash-specific fields, with Bro Lee's values:

| Field | Type | Default | Purpose |
|-------|------|---------|---------|
| `defaultAirdashDelay` | float | 0.075 |  |
| `airdashMaxTime` | float | 0.225 |  |

Fields unique to this preset:

| Field | Type | Default | Purpose |
|-------|------|---------|---------|
| `upDashTimeMultiplier` | float | 0.5 | Fraction of `airdashMaxTime` used for upward dash duration. |
| `enableCustomAirdashAnimation` | bool | true | Disable for bros whose sprite sheet doesn't match BroLee's airdash layout. |
| `upDashColumn` | int | 1 |  |
| `downDashColumn` | int | 2 |  |
| `horizontalDashColumn` | int | 0 |  |
| `horizontalDashWindupColumn` | int | 18 |  |
| `downDashSlowThreshold` | float | -50 | Vertical velocity threshold below which the down-dash shows the stomp frame instead of the jump frame. |
| `specialAttackSounds` | string[] | sourced from bro | Sounds played when an airdash begins. |

### Animation defaults

| Field | Default |
|-------|---------|
| `animationRow` | 6 |
