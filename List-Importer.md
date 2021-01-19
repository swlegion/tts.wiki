🚧 **Under Construction:** This is an experimental, work-in-progress feature. The information on this page is subject to breaking changes until a stable version is released. 🚧

## List Data Format
The mod supports importing lists from external list builders that conform to the following JSON schema:
```json
{
  "points": { "type": "integer" },
  "armyFaction": {
    "type": "string",
    "pattern": "^rebel|imperial|separatist|republic$"
  },
  "commandCards": {
    "type": "array",
    "items": { "type": "string" }
  },
  "units": {
    "type": "object",
    "properties": {
      "unitName": { "type": "string" },
      "upgrades": { "type": "array", "items": { "type": "string" } }
    }
  },
  "battlefieldDeck": {
    "type": "object",
    "properties": {
      "conditions": { "type": "array", "items": { "type": "string" }, "minItems": 4, "maxItems": 4 },
      "deployment": { "type": "array", "items": { "type": "string" }, "minItems": 4, "maxItems": 4 },
      "objective": { "type": "array", "items": { "type": "string" }, "minItems": 4, "maxItems": 4 }
    }
  }
}
```

## Unit and Upgrade Naming Convention
All card names must conform to these rules:
* Match the title exactly as it appears on FFG's cards
* Units that have a subtitle must concatenate that subtitle
* The string must be formatted as snake_case with the following rules:
  * Lower case, snake case
  * Spaces are converted to _
  * No more than one _ in a row, more than 1 is de-duplicated into 1
  * No leading or trailing _'s
  * All punctuation is removed (:, ', -)

Examples:
* Commander Luke => `"luke_skywalker_hero_of_the_rebellion"`
* Operative Luke => `"luke_skywalker_jedi_knight"`
* Jyn's SE-14 Blaster => `"jyns_se14_blaster"`
* Rebel Commandos => `"rebel_commandos"`
* Rebel Commandos Strike Team => `"rebel_commandos_strike_team"`

Counterparts should be modeled as separate units, rather than as components of another unit.

NOTE: *Names for Reconfigure or flip-able cards? Which side should they use? Maybe we enumerate all of these specifically?*

### Example List
The following is an example of JSON text that will successfully import into the mod:
> 🚧 Under Construction: this feature does not  work yet.
```json
{
  "points": 332,
  "armyFaction": "rebel",
  "commandCards": ["ambush", "son_of_skywalker", "push", "my_ally_is_the_force", "assault", "return of the jedi", "standing_orders"],
  "units": [
    { "unitName": "luke_skywalker_hero_of_the_rebellion", "upgrades": ["force_push", "recon_intel"] },
    { "unitName": "rebel_troopers", "upgrades": ["z_6_trooper"] },
    { "unitName": "rebel_troopers", "upgrades": ["z_6_trooper"] },
    { "unitName": "rebel_troopers", "upgrades": [] }
  ],
  "battlefieldDeck": {
    "conditions": ["clear_conditions", "hostile_environment", "limited_visibility", "minefield"],
    "deployment": ["advanced_positions", "battlelines", "major_offensive", "hemmed_in"],
    "objective": ["breakthrough", "intercept_the_transmissions", "key_positions", "recover_the_supplies"]
  }
}
```