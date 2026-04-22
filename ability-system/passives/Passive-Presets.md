The vanilla passive abilities available to custom bros. Passives are abilities like The Brocketeer's jetpack, Mr. Anderbro's airdash, Seth Brondle's hover, Snake Broskin's glider, and Broden's teleport. Click an ability name for its reference page.

## Usage

Add an entry to your bro's `"passives"` array with the `"preset"` field set to any name from the table below:

```json
{
  "passives": [
    {
      "preset": "Brocketeer"
    }
  ]
}
```

You can list more than one passive, and each can include field overrides alongside `"preset"`. See [[Specials & Melees]] for the full JSON configuration format and [[Common Ability Options]] for fields every passive supports.

## Abilities

| Preset | Source Bro | Conflicts with |
|--------|------------|----------------|
| [[Broden\|Broden-Passive]] | Broden | |
| [[Brocketeer\|Brocketeer-Passive]] | The Brocketeer | |
| [[BroLee\|Airdash-Passive]] | Bro Lee | `MrAnderbro` |
| [[BrondleFly\|BrondleFly-Passive]] | Seth Brondle | `SnakeBroskin` |
| [[MrAnderbro\|Airdash-Passive]] | Mr. Anderbro | `BroLee` |
| [[SnakeBroskin\|SnakeBroskin-Passive]] | Snake Broskin | `BrondleFly` |

## Redundancy

A passive attached to its own source bro is not activated, since the source bro already has that behavior built in. BroMaker logs a warning and skips the passive.

## Conflicts

Two pairs of passives conflict with each other: Snake Broskin's airplane glider with BrondleFly's hover, and Mr. Anderbro's airdash with Bro Lee's airdash. Listing two conflicting passives together attaches only the first and skips the second with a warning.

To bypass a conflict, add `"allowConflict": true` to the passive you want to keep despite the conflict:

```json
"passives": [
  {
    "preset": "SnakeBroskin"
  },
  {
    "preset": "BrondleFly",
    "allowConflict": true
  }
]
```

This forces the BrondleFly passive through the conflict check. Behavior with two simultaneously active passives is unpredictable, but the override is there for authors who want to experiment.
