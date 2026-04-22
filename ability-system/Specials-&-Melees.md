BroMaker custom bros can use any vanilla special, melee, or passive ability. Passives are abilities like The Brocketeer's jetpack, Mr. Anderbro's airdash, Seth Brondle's hover, Snake Broskin's glider, and Broden's teleport. Pick the abilities in JSON, override any fields you want to change, and BroMaker applies them when the bro spawns. Abilities work independently of the `characterPreset`, so you can mix abilities across bros.

## Reference pages

- [[Common Ability Options]]: fields every ability of a given type supports
- [[Special Presets]]: table of all specials, linking to each one's reference page
- [[Melee Presets]]: table of all melees, linking to each one's reference page
- [[Passive Presets]]: table of all passives, linking to each one's reference page

## JSON configuration

Abilities are defined inside your bro's JSON file, alongside `parameters` and the other top-level fields.

```json
{
  "name": "MyBro",
  "characterPreset": "Rambro",
  "special": {
    "preset": "BroHeart"
  },
  "melee": {
    "preset": "CherryBroling"
  },
  "passives": [
    {
      "preset": "Brocketeer"
    }
  ]
}
```

- `"special"` (optional) configures a single special ability.
- `"melee"` (optional) configures a single melee ability.
- `"passives"` (optional) configures zero or more passive abilities.

Each ability has a required `"preset"` key matching the ability's name. All other keys override fields on that ability. When a key is omitted, the ability's default value is used.

### Minimum configuration

The smallest valid JSON for a special:

```json
"special": {
  "preset": "Rambro"
}
```

This attaches Rambro's special with its default values.

### Overriding ability fields

Override any field on the ability by adding it alongside `preset`:

```json
"special": {
  "preset": "Rambro",
  "spawnOffsetX": 12,
  "spawnOffsetY": 10,
  "instantUse": true
}
```

Fields available on every special and melee are documented on [[Common Ability Options]]. Ability-specific fields (for example, `heroBoostDuration` on the BroHeart special) are documented on each ability's own page.

### Starting ammo

Ability-system specials don't have their own starting-ammo field. The bro's starting special ammo is set via the `originalSpecialAmmo` variable in the bro's `beforeStart` or `afterStart` section. See [[Variables]].

## Mixing abilities

Abilities are independent, so you can combine them across bros:

```json
{
  "characterPreset": "Rambro",
  "special": {
    "preset": "BroLee"
  },
  "melee": {
    "preset": "Broden"
  },
  "passives": [
    {
      "preset": "Brocketeer"
    },
    {
      "preset": "MrAnderbro"
    }
  ]
}
```

This bro uses the Rambro base, Bro Lee's special, Broden's melee, and the Brocketeer plus Mr. Anderbro passives.

### Character preset

Your bro's `characterPreset` is the vanilla bro your custom bro is built on top of. For abilities to work it must be a vanilla bro name (for example, `"Rambro"`, `"Brommando"`, `"Nebro"`). The `"CustomHero"` and `"SwordHero"` character presets do not accept abilities; see [[Creating a Bro Via Programming]].

When you attach a passive to the vanilla bro that already has that behavior built in (for example, the Brocketeer passive on a Brocketeer base), the passive is skipped with a warning in the log.

## Passive conflicts

The current conflict pairs are `SnakeBroskin` and `BrondleFly`, and `MrAnderbro` and `BroLee`. If you list two conflicting passives, the second one is rejected at load with a warning.
