# POC Color Mod: config guide

The mod reads `Modules\PocColor\config.json` when a campaign starts or loads. If the file is missing, the mod uses its built-in defaults (troops take the colors of their shield banner).

Ready-made configs are in the [`templates`](templates) folder (also available as optional files on Nexus). To use one, copy its `config.json` over `Modules\PocColor\config.json`.

| Template | What it does |
|---|---|
| `Default` | Original config by purpulez. Troops use the colors of their shield (mode 2); bandits and looters get random colors. |
| `KeepPlayerBanner` | When you rule a kingdom, your clan keeps its own colors, banner and shield in battle instead of the kingdom's. |
| `RandomTroops_ClanHeroes` | Regular soldiers get random colors; the player and all heroes use their clan colors. |
| `ByCulture` | Regular soldiers carry a shield of their culture and take its colors. Heroes keep their clan. |

The config is plain JSON: no comments. Keys that the mod does not know (like `_readme`) are ignored.

## Names

Everything is matched by the **name shown in game**, in the language you play in: kingdom names (`"Vlandia"`, `"Northern Empire"`), clan names (`"dey Meroc"`), unit names (`"Vlandian Knight"`, `"Derthert"`) and culture names (`"Vlandia"`, `"Empire"`, `"Sturgia"`, `"Aserai"`, `"Battania"`, `"Khuzait"`, `"Nord"`).

Special names:

| Section | Key | Applies to |
|---|---|---|
| `kingdoms` | `PlayerKingdom` | The kingdom the player belongs to, if it has no entry of its own |
| `clans` | `PlayerClan` | The player's clan, if it has no entry of its own |
| `units` | `Player` | The player character |
| `units` | `King` | Kingdom rulers |
| `units` | `Leader` | Clan leaders |
| `units` | `Hero` | Any other hero (lords, companions) |
| `units` | `Noble` | Regular soldiers of a culture's noble (elite) troop tree, such as knights and cataphracts. If there is no `Noble` entry they use `Trooper` |
| `units` | `Trooper` | Any other regular soldier |

A unit's own name always wins, even over tier and type rules. Otherwise the first special key that matches is used, in this order: `Player`, `King`, `Leader`, `Hero`, `Noble`, `Trooper`.

To configure troops by tier, type or culture instead of by name, use `tiers`, `types` and `cultures` inside `Trooper` and `Noble` (see below). For example, plain shields for levies and the lord's shield for the noble tree:

```json
"units": {
  "Trooper": { "tiers": { "1": { "combatShields": ["..."] }, "2": { "combatShields": ["..."] } } },
  "Noble": { "combatShields": [] }
}
```

An empty list (`[]`) removes any pool set higher up, so the soldier keeps the shield of their lord.

## Structure

```json
{
  "log": false,
  "generateTemplate": false,
  "defaultConfig": { ... },
  "kingdoms": { "Vlandia": { ..., "clans": { ... }, "units": { ... } } },
  "clans":    { "PlayerClan": { ..., "units": { ... } } },
  "units":    { "Trooper": { ... } },
  "groups":   [ { "units": ["Looter", "Sea Raider"], "mode": 1 } ]
}
```

More specific settings override less specific ones:
`defaultConfig` → kingdom → clan → clan inside kingdom → unit → unit inside kingdom → unit inside clan → unit inside clan inside kingdom.

`groups` give the same settings to a list of units (by name). A group's `name` is only a label.

## Settings

Any kingdom, clan or unit entry can use these:

| Setting | Value | Meaning |
|---|---|---|
| `mode` | number | How clothing colors are chosen (see below) |
| `color`, `color2` | list of colors | Primary and secondary color pools for modes 1, 11 and 3 |
| `banners` | list of banner codes | Banners carried by banner bearers (one is picked at random per soldier) |
| `shields` | list of banner codes | Shield designs (one is picked at random per soldier) |
| `combatBanners`, `combatShields` | list of banner codes | Same as above, but only in battle; they replace `banners`/`shields` there |
| `BearRulerColors`, `BearRulerBanner`, `BearRulerShield` | `"true"` / `"false"` | For the clan that rules a kingdom: use the kingdom's colors, banner and shield. Default `"true"` |
| `rulerMode`, `rulerColor`, `rulerColor2`, `rulerBanner`, `rulerShield` | | What the ruling clan uses when the BearRuler settings are on |
| `vars` | | Variables you can use inside banner codes |

Kingdom and clan entries also accept:

| Setting | Meaning |
|---|---|
| `kingdomBanner` (kingdoms) / `clanBanner` (clans) | Replaces the kingdom's or clan's banner on the map. Never applied to the player's clan |
| `primaryColor`, `secondaryColor` | Replace the kingdom's or clan's banner colors |
| `FollowKingdomColors` | `"true"`: the clan uses its kingdom's colors |
| `FollowKingdomBackgroundOnly` | `"true"`: only the background color follows the kingdom |

Colors can be a Bannerlord color id (`"88"`) or a hex color (`"#e41919"`).

### Modes

| Mode | Clothing colors |
|---|---|
| 0 | Unchanged |
| 1 | Random. Uses `color`/`color2` as pools if set, otherwise any color |
| 11 | Random, primary and secondary picked as a pair |
| 2 | From the soldier's shield: background and main icon color |
| 21 | From the shield, the two colors in random order |
| 22 | From the shield, any of its colors |
| 4 | From the soldier's banner: background and main icon color |
| 41 | From the banner, the two colors in random order |
| 42 | From the banner, any of its colors |
| 3 | Fixed: the first two entries of `color` |

Without any config the mode is 2.

### Culture, tier and troop type

Inside a unit entry you can narrow the settings further:

```json
"units": {
  "Trooper": {
    "cultures": {
      "Vlandia": {
        "shields": ["..."],
        "tiers": { "5": { "mode": 3, "color": ["#000000", "#ffffff"] } },
        "types": { "Cavalry": { "shields": ["..."] } }
      }
    }
  }
}
```

- `cultures`: by culture name
- `tiers`: by troop tier (1 to 6)
- `types`: `Mounted`, `Foot`, `Ranged`, `Melee`, `Cavalry` (mounted melee), `HorseArcher`, `Infantry` (foot melee), `Archer` (foot ranged)

## Banner codes

A banner code is the long dotted string Bannerlord uses for banners (for example `11.14.14.1536.1536.764.764.1.0.0.160.15.15.497.497.764.764.1.0.0`). You can get one from an online Bannerlord banner editor, or copy your own: the mod saves your banner as `clanBanner` in `Modules\PocColor\PlayerBanners\<save id>.json`.

## Common questions

**I became king of an existing kingdom and lost my banner.** In vanilla Bannerlord the ruling clan always uses the kingdom's banner on the campaign map; the mod does not change that. In battle, use the `KeepPlayerBanner` template (BearRuler settings set to `"false"` for `PlayerClan`). If your troops still carry the kingdom banner, add your own banner code to `PlayerClan` as `"banners": ["code"]` and `"shields": ["code"]`.

**I want my clan to carry its kingdom's banner in battle when I'm a vassal.** Put the kingdom's banner code in `PlayerClan` as `"banners"` and `"shields"`. The mod never changes your own clan banner on the map; change it with the banner editor if you want that too.

**Most of my cavalry has the kingdom's shield.** If your clan rules the kingdom, `BearRulerShield` (default `"true"`) gives your clan's soldiers the kingdom shield. Set it to `"false"`.

**How do I list every kingdom, clan, hero and troop?** Set `"generateTemplate": true` and start or load a campaign. The mod writes `Modules\PocColor\config.json.full.template` with every kingdom, clan and hero, and one group per culture with all its troops. Copy what you need into `config.json` and set `generateTemplate` back to `false`.

**Something doesn't apply.** Set `"log": true` and check `Modules\PocColor\log.txt`. Names must match the game text exactly.
