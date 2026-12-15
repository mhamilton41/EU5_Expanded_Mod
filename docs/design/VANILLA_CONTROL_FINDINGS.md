# Vanilla control, proximity, cores and subject types: findings

Status: read-only findings (15 Dec 2026), the device step D7 of [CONTROL_REWORK_0_8.md](CONTROL_REWORK_0_8.md).
No script was changed and the game was not started.

**Source.** The vanilla install folder (read only). Paths below are relative to `game\`. The files are split
three ways: `in_game\common` (script), `main_menu\common` (modifiers, game concepts, script values) and
`loading_screen\common\defines` (defines). The game build number is not in any file I read.
**Not reachable:** the game's `script_docs` folder (Documents folder; only the mod subfolder is connected).
So trigger names and value ranges come from how vanilla script uses them and from `trigger_localization`,
not from the official trigger list. Most of the control and proximity maths is hard-coded, so only its
inputs can be read here.

## 1. Control

- Per location, between 0 and 1. It moves toward the location's **max control** (concept text,
  `main_menu\localization\english\game_concepts_l_english.yml` lines 873 to 877). Control sets tax base,
  levies, assimilation and conversion speed, manpower and sailors. Max control comes mainly from proximity,
  then integration status and pop satisfaction. An army in the province or the cabinet action
  `increase_control` (and `increase_control_area`) raises it temporarily.
- Max control inputs found (`main_menu\common\static_modifiers`):
  - `integration.txt`: conquered `local_max_control -0.10` and `local_separatism 0.5`; integrated `+0.05`;
    core `+0.20` and `local_monthly_control +0.001`; colonized `local_monthly_control +0.001`.
  - `location.txt`: `capital` `+0.20` and proximity source 100; `historical_capital` `+0.10` and source 80;
    `proximity_to_capital` `local_max_control 0.75` (the name and value say it scales with proximity; the
    scaling itself is hard-coded); `location_base_values` `local_monthly_control 0.0005`.
- Defines (`loading_screen\common\defines\00_defines.txt`): `MONTHLY_CONTROL_DECAY 0.01`,
  `LOW_CONTROL_THRESHOLD_FOR_BEST_TAX 0.95`, `MILITARY_CONTROL_FLOOR 0.10`, `REBEL_LACK_OF_CONTROL_FACTOR 0.02`.
- Script: location triggers `local_control` (0 to 1, for example `local_control < 0.5`) and `max_control`;
  country trigger `average_control`; province trigger `province_average_control`; effect
  `change_control = <value>` using `control_weak_bonus 0.05`, `mild 0.10`, `severe 0.20`, `extreme 0.33`,
  `ultimate 0.50`, `radical` (penalty -1.00) from `main_menu\common\script_values\default_values.txt`
  (lines 456 to 466). Modifiers `local_max_control`, `global_max_control`, `local_monthly_control`
  (`modifier_type_definitions\00_modifier_types.txt` from line 5117).
- The mod's `fao_weak_control_2` (`local_max_control -10%`) is the same size as vanilla's conquered penalty.

## 2. Proximity

- Concept text (yml line 882 to 883): starts at 100% in the **owner's** capital and jumps to nearby locations,
  losing a "proximity cost" per jump that depends on topography, vegetation, roads, development and the
  land societal value on land, and on harbor capacity, maritime presence and the naval societal value at sea.
  The location trigger text says "distance to the owner's capital". A subject's land is therefore measured
  from the **subject's own capital**, not the overlord's.
- Extra sources (`local_proximity_source`): capital 100, historical capital 80, some capital buildings 80
  and 75, unique buildings 75 and 60, one Prussian secondary capital 50. A location holding such a
  building counts as a source (`has_proximity_source_building` trigger).
- Costs per jump, from files: topography `mountains -0.5`, `hills -0.25`, `wetlands -0.25`,
  `plateau -0.125` (plateau to plateau free), flatland none (`in_game\common\topography\00_default.txt`);
  vegetation `desert -0.05`, `farmland -0.05`, `woods -0.125`, `forest -0.25`, `jungle -0.5`
  (`vegetation\00_default.txt`); roads `paved +5`, `modern +10`, `railroad +15`, gravel none
  (`road_types\00_generic.txt`, "reduction of the distance to capital effect"). Country modifiers
  `<topography>_proximity_impact` exist. Sea costs are hard-coded (maritime presence, harbor capacity).
  The graphics defines have a `PROXIMITY_RIVER` line style, so rivers probably count; not confirmed in script.
- Script: the **location** trigger `proximity`, for example `proximity > 50` and `proximity > 0` (vanilla
  uses 50 as "relevant", `events\government\societal_values.txt`). The capital is 100, so the scale is 0 to
  100. Map mode `proximity` exists (design doc, section 1).
- Related define: `NLocation OVERSEAS_DISTANCE 150` (map units): locations beyond this distance to the
  capital are "distant overseas".
- Not found: the formula from proximity to max control, and whether proximity can cross owners.

## 3. Cores and integration

- **Integration status** has four values in script: `colonized`, `conquered`, `integrated`, `core`
  (a `none` static modifier also exists). The design doc said three. Effects: `conquered` to `integrated`
  by the cabinet actions `integrate_province` and `integrate_area`; `integrated` becomes `core` by itself
  when the primary or an accepted culture is the majority (concept text, yml 1140 to 1151 and 1612;
  `CORE_THRESHOLD 0.5`). Triggers `integration_level = <value>` (188 uses of `core` in vanilla),
  `integration_progress`, `province_average_integration`. Effect `change_integration_level = core|integrated`.
- **Core as a claim** is separate: location trigger `is_core_of = <country>`, country trigger `has_core`,
  effects `add_core` and `remove_core` (vanilla adds cores for other countries, for example
  `add_core = c:ENG`, and removes them). A lost core gives an easy casus belli. Cores gained through effects
  or kept after a loss disappear after `SCRIPTED_CORE_DURATION_YEARS 100` (`NCountry`) if the culture is wrong.
  Whether `integration_level = core` and `is_core_of = owner` always agree is not shown by the files.
- **Subject land:** the subject type files contain no handling of cores or proximity, and control only in
  one place: `conquistador` gives its subject `global_max_control +0.5` and `global_integration_speed_modifier +1.0`
  (searched).
  Whether an overlord keeps cores on its subject's land is therefore not visible in script (hard-coded or
  not done). Peace-deal code was not read.

## 4. Subject types

Files in `in_game\common\subject_types`. Vanilla has no mapping to five layers. It has one number,
`level`, described in `readme.txt` as "lower level = more autonomy; level 3 is subjects for annexation;
level 0 are subjects in name".

| Level | Types |
|---|---|
| 0 | tributary |
| 1 | march, tusi, samanta, pradhana_maha_samanta, colonial_nation, conquistador, trade_company, imperial_free_city |
| 2 | vassal, uc_bey, hanseatic_member, state_bank, maha_samanta, direct_imperial_free_city |
| 3 | appanage, fiefdom, dominion, familial_governor, pronoia (D008), secessionists |

The mod's `fao_french_fief_union` is level 1. Facts for the layer 3 or 4 decision (D5):
- **dominion:** level 3, only offered to England (`creation_visible` needs tag ENG or GBR). The subject
  has the overlord's ruler and religion, `strength_vs_overlord -0.25`, the subject cannot cancel it,
  the overlord can, cabinet efficiency -40%, annexation after 50 years. It has **no** `can_overlord_build_*`
  keys, so unlike vassal, appanage and fiefdom the overlord cannot build roads, buildings or RGOs in it.
- **fiefdom:** level 3, subject has the overlord's ruler, `strength_vs_overlord -0.5`, overlord can build.
- **appanage:** level 3, own ruler, neither side can cancel it, `strength_vs_overlord -0.40`, overlord can build.
- **vassal:** level 2, own ruler, overlord can cancel, `strength_vs_overlord -0.5`, overlord can build.
- Others carry `subject_pays` and war rules; none touches land control directly.

## 5. Script names usable for the 0.8 rules

Country scope: `top_overlord` (used as `top_overlord = root`, `exists = top_overlord`),
`overlord`, `is_subject_of`, `is_subject_or_below_of`, `is_subject_type`, `is_subject`, iterators
`any_subject`, `every_subject_or_below`, `any_overlord_or_above`. Location scope: `proximity`,
`local_control`, `max_control`, `integration_level`, `is_core_of`, `owner`. Country: `has_core`.
All are confirmed by vanilla usage, not by the official trigger list.

## 6. Corrections and what this settles for the design doc

- Section 3: integration has four statuses and cores are a second, separate list (section 3 above).
  Proximity is measured from the owner's capital, so subject land does not count the overlord's capital.
  Max control also comes from the integration status (`conquered -10%`, `integrated +5%`, `core +20%`).
- **D2:** script can read proximity (0 to 100) on any location, so "vanilla proximity above a threshold" is
  possible. Caveat: proximity moves when roads or ports change, so a layer built on it can change during
  play. `OVERSEAS_DISTANCE 150` is a vanilla distance rule the mod could reuse.
- **D4:** nothing in the subject type files strips or keeps cores (the only control rule there is conquistador's). Leaving cores vanilla changes nothing.
- **D5:** the table above is the full vanilla list with levels. Dominion is England-only and the overlord
  cannot build in it.
- **Realm (section 5 of the design doc):** `top_overlord` exists as a country link.
- Still unverified: proximity to max control formula, river and sea costs in script, the link between
  `integration_level = core` and `is_core_of`, core handling in peace deals, the exact game build.
