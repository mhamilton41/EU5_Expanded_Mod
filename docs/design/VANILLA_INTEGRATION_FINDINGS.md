# Vanilla integration, proximity modifiers and core gates: findings (0.8 D3 unknowns)

Status: read-only findings, 15 Dec 2026. Device step for the unknowns in
[CONTROL_EFFECTS_0_8_D3.md](CONTROL_EFFECTS_0_8_D3.md) section 10. No script was changed and the game was
not started. Source: the vanilla install folder (read only). Paths are relative to `game\`. The game build
number is not in any file I read. The `script_docs` folder is not reachable, so trigger and effect behaviour is
inferred from vanilla use and from localization text. Anything marked **in game** cannot be settled from files.

## 1. Headline findings (they change the D3 plan)

1. **Vanilla has no passive integration.** Concept text (`main_menu\localization\english\game_concepts_l_english.yml`
   lines 1143 and 1151): "Any conquered location can be integrated with a cabinet action"; conquered locations
   "need to be integrated with a cabinet action that targets the whole province, and whose speed depends on
   various factors including the number of locations, their culture, or their location rank". D3 section 3 assumed
   land integrates by itself and that a speed modifier could set 8/12/16/20 years. A speed modifier only
   speeds the cabinet action, and only while a cabinet member runs it. A passive timeline needs a script pass
   that adds `change_integration_progress` (see 3), or a change of design (see section 6 below).
2. **The base integration rate is not in any script or define.** Only its modifiers are readable (section 2). U1 can
   only be settled by measuring one province in game.
3. **The `integration_level = core` gate count is far higher than "about 40".** There are **206 uses in 61 files**:
   50 uses in 18 non-event files, and 156 uses in 43 event files (36 in `events\economy\industrialization_events.txt`
   and 27 in `muslim_school_events.txt` alone). Event files are very large (`flavor_ENG.txt` 24,374 lines,
   `flavor_TUR.txt` 18,171). Copying every file with a gate is not realistic; see section 5 for what is.
4. **Vanilla already promotes integrated land to core by itself** when it has a majority of the owner's primary
   or an accepted culture (core concept text, yml line 1612; define `CORE_THRESHOLD = 0.5`). So "integrated gets
   core numbers" matters only for land with a foreign majority culture.

## 2. U1: integration speed inputs (all additive percentages)

Modifier types (`main_menu\common\modifier_type_definitions\00_modifier_types.txt` lines 6268 to 6290):
`province_integration_speed` (category province, a plain value), `local_integration_speed` (location, plain),
`local_integration_speed_modifier` (location, percent), `global_integration_speed_modifier` (country, percent).

- The cabinet actions apply `province_integration_speed` while running: `integrate_province` and `integrate_area`
  1.0; `lat_reintegrate_province`, `mlo_restore_kingdom_lombardy`, `oma_zanzibar_integration` 1.5
  (`in_game\common\cabinet_actions\`).
- Location rank (`location_ranks\00_default.txt`): `local_integration_speed_modifier` megalopolis -1.00 (line 24),
  city -0.5 (line 98), town -0.25 (line 157), rural settlement none. Big towns integrate slower.
- Country sources of `global_integration_speed_modifier` (examples): age 5 absolutism unique +0.25
  (`age\00_default.txt` line 253); auto modifier `power_projection` +0.01 per scaled point and a legitimacy
  modifier +0.2 (`auto_modifiers\country.txt` lines 1144, 1472); laws +0.1 and +0.2 (`laws\01_common.txt`),
  `00_monarchy.txt` +0.10; republic -0.25 (`government_reforms\republic.txt`); `conquistador` subject type +1.0;
  advances +0.05 to +0.2; ruler trait +0.25; one reform `local_integration_speed_modifier` +0.25 and the peasants
  estate privilege `local_integration_speed` +0.10.
- Scripted shortcuts exist: effect `change_integration_progress = <value>` (vanilla uses 20, 30, 100 and
  script values; `peace_treaties\scaligeri_peace_treaties.txt` uses 100 to finish at once), trigger
  `integration_progress`.
- Nothing in `loading_screen\common\defines\00_defines.txt` sets the rate. The integration defines there are AI
  weights and `CONQUERED_LOCATION_INTEGRATION_DECAY -0.1` per month (progress lost on a conquered location
  not owned by the conqueror, `-0.025` while occupied by it) and `CONQUERED_LOCATION_INTEGRATION_REBELLION_HIT -10`.
- **Settle in game:** progress per month for one province under `integrate_province` with a known cabinet member
  and known modifiers (needed for any "years" figure).

## 3. U5: progress scale

- Location trigger `integration_progress` is **0 to 100**: vanilla tests `integration_progress <= 60` and
  `NOT = { integration_progress = 100 }`, and `change_integration_progress = 100` completes it
  (`parliament_issues\03_nobles_estate_parliament_issues.txt`, `scaligeri_peace_treaties.txt`).
- Province trigger `province_average_integration` is **0 to 1** (`> 0.9`, `< 1`).
- `integration_progress` is used on conquered land (the cabinet action selects only provinces holding a conquered
  location, `integrate_province.txt`). Whether it can be written on land the cabinet is not working: **in game**.
  Vanilla does it: `_hardcoded.txt` line 4980 (Andalusi culture share on conquest) and line 5382 (a Byzantine
  bonus) write progress with no cabinet action, so the effect works outside the action.
- Consequence: a script pass that adds progress each month to conquered locations is possible with only the
  game's own effect. It is not a saved variable.

## 4. U4: proximity modifiers

- Country modifiers `<topography>_proximity_impact` (flatland, mountains, hills, plateau, wetlands, ocean,
  deep ocean, coastal ocean, inland sea, narrows, lakes, high lakes, salt pans, atoll, and the `*_wasteland` types),
  lines 17229 to 17376 of the same file. All are `percent = yes`, `color = bad`, category country.
  **They are a percent of that terrain's jump cost, and negative reduces it:** vanilla's `capital_in_topography.txt`
  gives `flatland_proximity_impact = -0.2`, `mountains_proximity_impact = -0.2` and so on. So -0.5 halves the cost.
  **No vegetation impact modifier exists** (forest, woods, jungle costs cannot be changed by modifier).
- **No global proximity efficiency modifier was found.** (A define comment mentions a "global proximity speed
  modifier"; I did not find a type with that name.)
- `local_proximity_source` (location, plain value) and `local_proximity_source_modifier` (location, percent), lines
  5490 to 5500. **They are location-category, so a location modifier can carry a proximity source**; vanilla does
  (`location.txt` capital 100 and historical capital 80, one event modifier 20). The mod's local anchors (D3
  section 5.2) are therefore possible as a location modifier set by script.
- `proximity_to_capital` (`static_modifiers\location.txt` line 542) is `local_max_control 0.75`; the scaling by
  the proximity value is hard-coded. Roads are `road_types`; `AI_PROXIMITY_SOURCE_MINIMUM_DISTANCE 150` stops AI
  sources closer than 150 map units (a rule for AI building choice only).
- **In game (U8):** whether a location `proximity` trigger is the live value and updates after a modifier change.

## 5. U9: files with `integration_level = core` gates

Counted with the pattern `integration_level = core` (not `union_integration_level`, not icon or text lines).
"Pairs" = the use sits within three lines of `integration_level = integrated`, so it already accepts integrated
land and needs no edit. "Not" = written as `NOT = { integration_level = core }`.

### 5.1 Non-event script (18 files, 50 uses)

| File (under `in_game\`) | Uses | Pairs | Not | What it checks |
|---|---|---|---|---|
| `common\scripted_triggers\unit_triggers.txt` | 21 | 21 | 0 | unit unlocks: all already "integrated or core" |
| `common\cabinet_actions\integrate_province.txt` | 1 | 1 | 0 | `is_finished`: already includes integrated |
| `common\cabinet_actions\lat_reintegrate_province.txt` | 1 | 1 | 0 | same |
| `common\cabinet_actions\mlo_restore_kingdom_lombardy.txt` | 1 | 1 | 0 | same |
| `common\cabinet_actions\oma_zanzibar_integration.txt` | 1 | 1 | 0 | same |
| `common\country_interactions\appanage_seize_court_resources.txt` | 5 | 5 | 0 | already paired |
| `common\missions\generic_colonize_explore_mission_pack.txt` | 2 | 2 | 0 | already paired |
| `common\unit_types\1_uniques_for_age_4_reformation.txt` | 1 | 1 | 0 | already paired |
| `common\building_types\estate_buildings.txt` | 4 | 0 | 2 | line 98: `location_potential` of the minor noble building (core only); line 114: removed if not core and no parliament seat; line 920 and 927: pirate-haven building `allow` and `remove_if` |
| `common\building_types\event_only_buildings.txt` | 1 | 0 | 1 | line 977: building removed if the location is not core |
| `common\cabinet_actions\aptekarsky.txt` | 2 | 0 | 0 | lines 11 and 38: action allowed and enabled only if every location in the province is core |
| `common\cabinet_actions\peasant_labor_rights_action.txt` | 2 | 0 | 0 | same, lines 12 and 38 |
| `common\cabinet_actions\study_institutions.txt` | 1 | 0 | 0 | line 30: visible only if every location is core |
| `common\generic_actions\rise_of_the_ottomans.txt` | 2 | 0 | 1 | Ottoman-only action: enabled needs a non-core location; a cost term counts core |
| `common\on_action\_hardcoded.txt` | 1 | 0 | 1 | line 5258: a selected-core-region effect (a `rot_has_selected_core_region` event path) |
| `common\script_values\event_illustration_values.txt` | 1 | 0 | 0 | event picture choice only |
| `common\scripted_effects\00_event_illustration_effects.txt` | 2 | 0 | 0 | event picture choice only |
| `gui\filters\05_location.txt` | 1 | 0 | 0 | the location-list filter "core" (UI) |

**Gameplay files that would need an edit if integrated land must pass the same gates as core:** `estate_buildings`
(4), `event_only_buildings` (1), `aptekarsky` (2), `peasant_labor_rights_action` (2), `study_institutions` (1).
That is **5 files, 10 uses**. `rise_of_the_ottomans` and the line 5258 use in `_hardcoded` belong to the Rise of the Ottomans scripts and are optional. The two
event-picture files and the GUI filter are cosmetic. **`_hardcoded.txt` has 6,603 lines and
`estate_buildings.txt` 1,157**: copying them is heavy and breaks on every patch.

### 5.2 Event files (43 files, 156 uses, 11 already paired, 10 "not")

Most uses are event conditions. All paths are under `in_game\events\`; the number is the count of
`integration_level = core`, then in brackets how many of those are already paired with integrated.
`DHE\`: flavor_BYZ 1 (1), flavor_CAS 1, flavor_ENG 5 (4), flavor_ETH 2, flavor_FRA 1, flavor_HAB 2, flavor_IRO 1,
flavor_KOR 1, flavor_MAL 1, flavor_MAM 6, flavor_PUE_tribes 2 (2), flavor_TUR 4, flavor_bav 4, flavor_bng 1,
flavor_chb 1, flavor_chi 1, flavor_dah 1, flavor_geo 2 (2), flavor_ira 2, flavor_mlo 1, flavor_nap 1, flavor_pap 1,
flavor_plc 1, flavor_tim 1. Others: `character\consort_events` 1, `character\personality_events` 2,
`disaster\decline_of_majapahit` 1, `economy\corruption_event` 2 (2), `economy\industrialization_events` 36,
`economy\prices` 1, `government\mysticism_vs_jurisprudence` 3, `government\parliaments` 9,
`government\societal_values` 1, `innovativeness_events` 1, `institution_events` 3, `religion\catholic_flavor` 2,
`religion\confucian_events` 8, `religion\muslim_flavor` 4, `religion\muslim_school_events` 27,
`situations\golden_age_of_piracy` 6, `situations\red_turban_rebellions` 1, `situations\western_schism` 4.
Event files can be very large (`DHE\flavor_ENG.txt` 24,374 lines, `DHE\flavor_TUR.txt` 18,171,
`government\societal_values.txt` 12,691). Only the 4 files with every use paired need no edit.

### 5.3 What this means for decision 4 (path A)

Path A as decided (override `integration.txt` and edit every core gate) would touch 61 files, 43 of them large
event files. A smaller version of path A gives the same player-visible result:

- **A-small:** override only `main_menu\common\static_modifiers\integration.txt` (about 40 lines; integrated gets
  core's `local_max_control +0.20` and `local_monthly_control +0.001`, conquered and colonized unchanged), and edit
  only the **5 gameplay gate files** in section 5.1 if the owner wants those few buildings and cabinet actions
  to work on integrated land. Events keep checking real core status; vanilla already promotes majority-culture
  land to core, so only foreign-culture integrated land would miss a flavor event. Nothing else changes. This is a
  smaller form of path A; **it needs the owner's choice** because it differs from "edit about 40 gates".
- **A-full:** all 61 files (not recommended; 156 event uses, each patch breaks the copies).
- **B:** promote by script (the earlier recommendation); no vanilla copy. Still unknown: does promoting add a claim
  (U6, in game).

## 6. U6: `change_integration_level = core` and on_actions

- Vanilla scripts that set core also add a claim in a separate line: `flavor_chi.txt` line 8186 and 8187
  (`change_integration_level = core` then `add_core = scope:target_country`), `flavor_DLH.txt` lines 196 to 198.
  This suggests the level change does not by itself add a claim for a *different* country, but nothing shows what
  it does for the owner. **In game:** run `change_integration_level = core` on an integrated location whose claim
  list is known, then look at `is_core_of`.
- **No on_action fires when a location becomes integrated or core.** The on_action list
  (`in_game\common\on_action\`) has only `on_integrated_in_union_removal` (personal union, `country_yearly.txt`
  line 924). Periodic passes would use `location_pulses.txt` style pulses (volcano, earthquake, weather exist as
  monthly location pulses) or the country monthly and yearly pulses. There is no event-driven hook.
- A Timurid script in `_hardcoded.txt` (line 2376) sets `change_integration_level = integrated` directly on
  conquered land, so the effect works there without a cabinet action.

## 7. Not settled by files (needs the game)

| # | Question | Test |
|---|---|---|
| U1 | Base progress per month of `integrate_province` | Start it on a province with known modifiers; read `integration_progress` monthly |
| U2, U3 | Real max control and monthly control growth on sample land | Console look, then a few months |
| U5 | Can a script write progress on land with no cabinet action running | Run `change_integration_progress = 10` in the console on a conquered location |
| U6 | Does `change_integration_level = core` add the owner to `is_core_of` | Console check |
| U7 | Cost of a world pass | Time one monthly pass in a large late-game save |
| U8 | Is the `proximity` trigger live and does a modifier change feed back | Console, add a `local_proximity_source` modifier, read `proximity` next month |

## 8. Impact on the D3 plan (for the owner)

- **Passive integration timeline (D3 decision 1, 8/12/16/20 years)** cannot be a speed modifier. Two routes: a
  monthly script pass adding progress by culture and religion band (works, game-only effects, no saved variable;
  needs U5 and U7 checked), or keep the cabinet action and raise its speed with modifiers (the player still has to
  assign a cabinet member). Decision needed.
- **Core numbers (decision 4):** see 5.3. The gate count is 206, not about 40.
- **Anchors and proximity softening (decision 3):** feasible with location modifiers, country topography
  modifiers (percent of cost), and no vegetation modifier.
