Fields every ability shares. The per-ability pages ([[Special Presets]], [[Melee Presets]], [[Passive Presets]]) list only the fields unique to that ability. Anything here is settable on any ability of the matching slot.

JSON is case-sensitive. Use the exact field names shown below.

## Animation (all abilities)

Available on every ability. Each ability has its own default values for these, matched to the source bro's sprite sheet. Override them when pointing an ability at your own sprite.

| Field | Type | Default (passive) | Default (special) | Default (melee) | Purpose |
|-------|------|-------------------|-------------------|-----------------|---------|
| `animationRow` | int | 1 | 5 | 1 | Row of the primary animation. |
| `animationColumn` | int | 25 | 17 | 25 | Starting column of the primary animation. |
| `animationFrameCount` | int | 7 | 8 | 7 | Number of frames. |
| `frameRate` | float | 0.025 | 0.0334 | 0.025 | Seconds each frame is held. |

The defaults above apply when an ability doesn't set its own. Most abilities do, so the value in an ability page's "Animation defaults" table is the effective default for that ability.

Abilities with multiple animations have additional row/column fields per animation. Those are documented on the individual ability pages.

## Special options

These fields exist on every special ability.

| Field | Type | Default | Purpose |
|-------|------|---------|---------|
| `triggerFrame` | int | 4 | Animation frame at which the special fires. |
| `spawnOffsetX` | float | 0 | Horizontal spawn offset from the bro. |
| `spawnOffsetY` | float | 0 | Vertical spawn offset from the bro. |
| `instantUse` | bool | false | Fire on press without playing the animation. |
| `blockMovement` | bool | false | Lock movement during the animation. |
| `deactivateGun` | bool | true | Hide the gun sprite during the animation. |
| `throwSounds` | string[] | sourced from bro | Sounds for the throw. |
| `attackSounds` | string[] | sourced from bro | Attack hit-feedback sounds. |
| `specialAttackSounds` | string[] | sourced from bro | Sounds for the main effect. |

### Grenade-throw shared fields

These fields apply to every grenade-throwing special: `Rambro`, `BaBroracus`, `BrodellWalker`, `Broffy`, `BroHard`, `DemolitionBro`, `DirtyBrory`, `TankBro`, `TollBroad`, `TrentBroser`.

| Field | Type | Default | Purpose |
|-------|------|---------|---------|
| `grenadeName` | string | set by each ability | Grenade prefab to throw. See [[Grenade Names]] for the full list. |
| `triggerSpecialEvent` | bool | true | Trigger the bro's special event for stat tracking. |
| `throwForceX` | float | 200 | Horizontal throw speed for a standard throw. |
| `throwForceY` | float | 150 | Vertical throw speed for a standard throw. |
| `feetOffsetX` | float | 6 | Horizontal spawn offset when throwing from a ducked position. |
| `feetOffsetY` | float | 3 | Vertical spawn offset when throwing from a ducked position. |
| `feetForceX` | float | 30 | Horizontal throw speed when throwing from a ducked position. |
| `feetForceY` | float | 70 | Vertical throw speed when throwing from a ducked position. |

### Shockwave shared fields

These fields apply to every shockwave special: `BroCeasar`, `Bronan`.

| Field | Type | Default | Purpose |
|-------|------|---------|---------|
| `lethal` | bool | true | When false, the shockwave stuns but does not kill enemies. |
| `shockwaveRange` | float | 144 | Radius of the shockwave explosion. |
| `groundDamageRange` | float | 16 | Radius of the ground-tile damage applied on takeoff. |
| `groundDamage` | int | 20 | Damage dealt to ground tiles on takeoff. |
| `jumpForceNormal` | float | 210 | Upward launch force applied when activating without a dash. |
| `jumpForceDashing` | float | 280 | Upward launch force applied when activating while dashing. |
| `blastForceNormal` | float | 90 | Horizontal blast force added when activating without a dash. |
| `blastForceDashing` | float | 200 | Horizontal blast force added when activating while dashing. |
| `pressSpecialSoundVolume` | float | 0.5 | Volume for the sound played when the special is pressed. |
| `useSpecialSoundVolume` | float | 0.4 | Volume for the shockwave impact sound. |
| `useSpecialAttackFrame` | int | 2 | Animation frame index at which the shockwave triggers on landing. |
| `stampDelay` | float | 0 | Seconds after landing during which player input is suppressed. |
| `slamGravityMultiplier` | float | 0.5 | Gravity multiplier during the downward slam phase. Lower values slow the descent. |
| `special3Sounds` | string[] | sourced from bro | Sound played on shockwave impact. |

## Melee options

These fields exist on every melee ability.

### Timing

| Field | Type | Default | Purpose |
|-------|------|---------|---------|
| `hitFrame` | int | 3 | Frame at which the swing connects. |
| `restartFrame` | int | 3 | Earliest frame at which a combo restart is allowed. |
| `endFrame` | int | 6 | Frame at which the animation ends. |
| `hitFrameCounterDelay` | float | 0.066 | Extra pause on the hit frame. |
| `attackOnFollowUpFrames` | bool | true | Keep trying to hit on frames after `hitFrame` until something connects. |

### Hit detection

| Field | Type | Default | Purpose |
|-------|------|---------|---------|
| `damage` | int | 4 | Damage dealt to units. |
| `damageType` | string | `"Knifed"` | Type of damage dealt to hit units. |
| `knockbackX` | float | 200 | Horizontal knockback. |
| `knockbackY` | float | 500 | Vertical knockback. |
| `hitRangeX` | float | 14 | Horizontal extent of the hit box. |
| `hitRangeY` | float | 24 | Vertical extent of the hit box. |
| `hitOffsetX` | float | 8 | X offset of the hit box from the bro. |
| `hitOffsetY` | float | 8 | Y offset of the hit box from the bro. |
| `hitTerrain` | bool | true | Damage terrain blocks and doors. |
| `terrainDamage` | int | 2 | Damage dealt to terrain blocks. |

### Jumping animation

When the bro is airborne, melee animation uses a separate row/column.

| Field | Type | Default | Purpose |
|-------|------|---------|---------|
| `jumpingAnimationRow` | int | 6 | Row for jumping and dashing melee. |
| `jumpingAnimationColumn` | int | 17 | Starting column for jumping and dashing melee. |

### Sounds

| Field | Type | Default | Purpose |
|-------|------|---------|---------|
| `meleeHitSounds` | string[] | sourced from bro | Hit-connect sounds. |
| `missSounds` | string[] | sourced from bro | Miss sounds. |
| `meleeHitTerrainSounds` | string[] | sourced from bro | Terrain-hit sounds for knife-type melees. |
| `alternateMeleeHitSounds` | string[] | sourced from bro | Alternate hit sounds for non-knife melees. |

## Passive options

Passive abilities add no new JSON-settable fields beyond the shared animation fields. Individual passives add their own fields, documented on their own pages.

## Sound sourcing and overrides

Every ability has a source bro from which it pulls its default sound clips. The source bro is fixed per ability (the Brocketeer special sources from The Brocketeer, the Rambro special sources from Rambro, and so on).

You can override any sound array in JSON by providing an array of file names:

```json
{
  "special": {
    "preset": "Rambro",
    "throwSounds": ["myThrow1.wav", "myThrow2.wav"]
  }
}
```

File names are relative to the mod folder. When a sound array is not set in JSON, the ability loads the default clips from the source bro when the bro spawns.

## Example

An example with all three ability slots filled:

```json
{
  "special": {
    "preset": "BroHeart",
    "heroBoostDuration": 7
  },
  "melee": {
    "preset": "CherryBroling"
  },
  "passives": [
    {
      "preset": "Brocketeer"
    },
    {
      "preset": "BrondleFly"
    }
  ]
}
```

- `preset` is required on every ability.
