# 0.8 Control, proximity and cores: design draft

Status: draft for discussion (15 Dec 2026). D1 decided: display first. Step 1 (the world-wide display) is built, see STATUS.md; nothing else is built.
Goal (owner): the whole world follows the five-layer relationship tier list from 0.1, and the player can
see it. General-purpose, so any code goes in neutral files (CLAUDE.md rule), never in `fao_hyw_*`.

## 1. What was read

The full findings, with file paths and numbers, are in [VANILLA_CONTROL_FINDINGS.md](VANILLA_CONTROL_FINDINGS.md) (another thread read the same files the same day; the two agree).

- **This repository**, including the vanilla copy of `map_modes.txt`.
- **The vanilla game folder (`game`), read only, 15 Dec 2026** (game 1.4.9 files on the owner's PC):
  `loading_screen/common/defines/00_defines.txt`, `main_menu/localization/english/game_concepts_l_english.yml`,
  `main_menu/common/static_modifiers/location.txt`, `in_game/common/subject_types/` (all files and the
  readme), `cabinet_actions/integrate_province.txt`, and searches for the triggers named below.
- **Not read:** the game's generated script docs (the full trigger list), and the exact control and
  proximity formulas (they live in code, not script). Nothing was run in game. Details marked "check"
  below need one in-game look.

## 2. How 0.1 works today (the mod)

- Layers 1 to 5 (direct, local administration, semi-autonomous, autonomous, military control) are a
  saved location variable `fao_tier`, set by `fao_set_layer` in `fao_effects.txt`.
- Only France and England are covered. `fao_audit_realms` walks four hard-coded regions (France,
  Flanders, Great Britain, Ireland). Rules name `FRA` and `ENG` directly.
- Layer 1 vs 2 is a map-distance test: within 110 map units of the capital (`fao_near_capital`), and not
  English land across the sea. It does not use vanilla proximity.
- Layer 3 is a direct subject of a type in a fixed list (appanage, fiefdom, dominion, the mod's union
  fief). Layer 4 is every other subject, however far down. Layer 5 is integration level "conquered".
- The Administration map mode reads `fao_tier`. Tooltips add French zones and feudal relationship.
- The only control effect in the mod is `local_max_control -10%` on French crown land in layer 2
  (`fao_weak_control_2`). No change to proximity or cores.
- Layers refresh yearly and monthly (conquest status) from `FRA`-triggered on_actions.

## 3. How vanilla works (read from the game files)

- **Control** is per location. It sets the location's tax base, army and navy levies, speed of
  assimilation and conversion, and monthly manpower and sailors. It moves slowly toward the location's
  **max control**.
- **Max control** comes mainly from **proximity**; integration status and pop satisfaction also play a
  part. Stationing an army and the "increase control" cabinet action raise it for a while. Static
  modifier `proximity_to_capital` gives `local_max_control 0.75`.
- **Proximity** starts at 100% in the owner's capital and jumps to nearby locations, losing some at every
  jump (the proximity cost). Cost depends on topography and vegetation; roads, development and the
  land societal value cut it on land; harbour capacity, maritime presence and the naval societal value
  cut it at sea. Buildings can be proximity sources (`local_proximity_source`). Proximity is read in
  script as a location trigger, for example `proximity < 25` in a building condition (check the scale:
  it looks like 0 to 100).
- **Integration status** has four values: colonized, conquered, integrated, core. A conquered location
  is integrated by a cabinet action (`integrate_province`, `integrate_area`). Core needs a large
  share of the owner's primary or accepted cultures. A core makes a lost location easy to reclaim by war;
  cores gained by effects, or lost to other countries, fade after `SCRIPTED_CORE_DURATION_YEARS`.
- **Subjects** have their own capital. The concept text says proximity is measured to "the capital of its
  owner", so a subject's land is measured from the subject's capital, not the overlord's. (Check in game.)
- **Subject types carry a `level` from 0 to 3** (readme: "level 3 is subjects for annexation, level 0
  are subjects in name"). Level 3: fiefdom, appanage, dominion and others. Level 2: vassal and others.
  Level 1: march, colonial nation and others. Level 0: tributary. The full table is in
  [VANILLA_CONTROL_FINDINGS.md](VANILLA_CONTROL_FINDINGS.md), section 4. The mod's own
  `fao_french_fief_union` is level 1.
- **Dominion** is England-only and the overlord cannot build in it (no `can_overlord_build_*` keys), unlike
  vassal, appanage and fiefdom. That is a reason to treat it as more autonomous (see D5).
- **Script tools that exist:** scope `top_overlord`, trigger `is_subject_or_below_of`, `is_subject_type`,
  `integration_level`, `is_core_of`, `has_core`, `proximity` on locations.

## 4. Proposed principles (to settle first)

1. **A layer says how the land is held, not where it is.** One rule, the same for every country.
2. **The realm is the top overlord's.** Land is measured against the top of the chain. A country with no
   subjects has layers 1, 2 and 5 only. A subject's own land is layer 3 or 4 in its lord's realm.
3. **Layers should not fight vanilla.** Where vanilla control, proximity or cores already express the
   layer, show it instead of changing it. Add a number only where the layer is not otherwise visible.
4. **Obvious beats precise.** The player should learn a location's layer in one look.

## 5. How the rules should change

| Part | Today | Proposed |
|---|---|---|
| Who is covered | France and England | Every country with land |
| Realm | Hard-coded tags | The owner's `top_overlord` (scope exists in vanilla script) |
| Layer 1 vs 2 | 110 map units from the capital | Vanilla proximity above a threshold, if script can read it; else distance scaled to the realm (decision D2) |
| Layer 3 vs 4 | Fixed list of subject types | Vanilla subject `level`: 3 is layer 3, 2 and below layer 4; tributaries a question (decision D5) |
| Layer 5 | Integration "conquered" | Same, world-wide |
| Control effect | -10% max control, French layer 2 | Display only first (D1). If effects follow: the same -10% for layer 2 everywhere (D3) |
| Cores | Untouched | Untouched; the map shows who holds the core (D4) |
| Storage | Location variable `fao_tier`, set by script over four regions | Live in the map mode, no new saved data (D6) |

**Cost note.** Writing `fao_tier` on every owned location in the world would put thousands of variables
in every save and need a world-wide monthly walk. Computing the layer inside the map mode and tooltips
avoids both. The catch: other script cannot read it, so any control effect later needs its own limited
walk (only countries that have subjects or layer 2 land).

## 6. How it shows to the player

- **Administration map mode, world-wide.** Same five colours, every realm at once. Selecting a country
  highlights its realm.
- **Location tooltip:** "Layer 2, Local administration. Held by X, subject of Y" (plus French zone
  text for France, as now).
- **Country tooltip line** (to check what vanilla allows): the realm's share of land by layer.
- **No per-location modifiers world-wide.** The current `fao_tier_*` label modifiers stay only where
  they exist today.
- Legend text and the layer names stay as 0.1 has them.

## 7. What it changes in 0.1

- `fao_set_layer`, `fao_near_capital`, `fao_audit_realms`, `fao_layer_outdated` and the
  `FRA`-triggered on_actions lose their France/England and region lists, or are replaced by live triggers.
- French feudal relationship and zones (`fao_relationship`, `fao_zone`) stay as a French flavour
  layer, moved out of the neutral layer rule.
- The dominion question (layer 3 or 4) comes back: it is part of D5.
- `-10% max control` becomes a general rule or is dropped (D3). `docs/BEHAVIOUR.md`,
  `docs/CODE_MAP.md` and the map mode copy hash change.
- Saved variables: none new if D6 is "live". Retiring `fao_tier` is a change to a saved variable and
  needs approval.
- The map mode is a vanilla copy (`map_modes.txt`): a reviewer is required.

## 8. Open decisions (owner)

- **D1. Order. DECIDED (owner, 15 Dec 2026): display first.** World-wide display first, no gameplay
  change; control effects in a second step.
- **D2. Layer 1 vs 2 rule. DECIDED (owner, 15 Dec 2026): distance now, proximity later.** The world-wide
  display keeps the map-distance test from 0.1 (scaled to realm size); the move to proximity comes with
  the control effects in the second step. Options considered: proximity now; scaled distance only.
  Original note: vanilla proximity, or map distance (scaled to realm size). Recommended:
  proximity. It is readable in script and counts roads and ports, which is what the layer is about.
  One in-game check of its scale is still needed.
- **D3. Control and integration effects (second step).** DECIDED in six parts (owner, 15 Dec 2026): 8/12/16/20 year integration, conquest floor as proposed, anchors on, core numbers by override of the vanilla files (path A), layer 2 -10% dropped, layer 1 vs 2 stays on map distance (so the proximity step of D2 is dropped). Numbers are proposals to calibrate in game. Detail: [CONTROL_EFFECTS_0_8_D3.md](CONTROL_EFFECTS_0_8_D3.md). None / -10% max control on layer 2 for every
  country / a fuller table / the owner's own list (integration off the cabinet and faster, softer proximity
  decay, local anchors). Recommended: decide after D1 is built and seen; section 9 has the inputs.
- **D4. Cores. DECIDED (owner, 15 Dec 2026): remove the core status, keep claims.** Option 1 of section 10:
  integrated land gets what core gives today; the claim list stays (renamed claim in text) so conquest wars
  and the Hundred Years' War claims keep working. A gameplay change, second step. Earlier direction:
  remove cores entirely. Replaces the earlier default
  "leave vanilla". What that means, and one open question (which of the two things called "core" goes),
  are in section 10.
- **D5. Subject types. DECIDED (owner, 15 Dec 2026): vanilla level, no tributaries.** Level 3 is layer 3 (dominions
  included), levels 2 and 1 are layer 4, tributaries are outside the tiers. Options considered: tributaries
  as layer 4; an own list with dominions in layer 4. Use vanilla subject `level` instead of a fixed list: level 3 (fiefdom, appanage,
  dominion) is layer 3; levels 2 and 1 are layer 4; level 0 tributaries are either layer 4 or outside
  the tiers. This puts dominions in layer 3, as the script does now, not layer 4 (owner's tentative
  view, 15 Dec). 
- **D6. Storage.** Default, unless the owner objects: live in the map mode, no new saved data. It follows
  from D1 and D2 (the distance test can be evaluated live). Saved variables as today are the alternative.
- **D7. Device step.** DONE 15 Dec 2026 (read only). Section 3 is its result.

## 9. The owner's own complaints (second step, after D1)

Raised 15 Dec 2026, with the player research in
[PLAYER_WISHES_INTEGRATION_CONTROL.md](PLAYER_WISHES_INTEGRATION_CONTROL.md): integration needs cabinet
members and takes about 100 years; England has poor control around Plymouth and near Scotland; land
France takes sits near 0 control. These are base game rules, not the mod's, and they belong to the
control-effect step (D3), not to the world-wide display.

**Mod-side check (done by reading the script).** `fao_weak_control_2` (-10% max control) is only applied
when `fao_relationship = 1`, which is set only for land in France and Flanders owned by France. It is
never applied to England, so it cannot explain Plymouth or Scotland. It also never applies to conquered
land (layer 5); it starts only once land is integrated. So the mod is not the cause of either complaint.
It does make integrated French crown land harder to hold (a general rule would spread that to every
country, see D3).

**Ideas players rank highest** (thread counts, not votes): local anchors give proximity (6), softer
distance decay (5), faster integration (4), integration not tied to the cabinet (4), satisfaction as a
control source (4), a smaller core step (3), a recovering recently-conquered state (3). The research doc
lists sources.

## 10. Removing cores (owner direction, 15 Dec 2026)

The owner's reasoning: a "core" has no real-life meaning. That is right, and it helps, because the game
uses the word for **two different things**:

| | What it is | Where it lives | What it does |
|---|---|---|---|
| **A. Core status** (administrative) | The top of four integration levels: colonized, conquered, integrated, core | `integration_level = core` | +20% max control (integrated gives +5%), no separatism, no assimilation penalty, only primary-culture pops grow, vision when occupied. Reached by itself from integrated when the primary or an accepted culture is the majority |
| **B. Core as a claim** (legal) | A per-country list of locations it may demand | `is_core_of`, `add_core`, `remove_core` | The conquest casus belli (and its fabricated and parliament versions) exists only for locations that are the actor's cores; also some buildings, HRE and subject-land actions, and AI attitude values |

**What else in vanilla reads core status (A).** About 40 uses of `integration_level = core` in vanilla
script: unit and levy unlock triggers (`unit_triggers.txt`, around 20), estate buildings (a parliament seat
building needs a core location), the cabinet actions for peasant labour rights, study institutions and
`aptekarsky`, and the appanage "seize court resources" interaction. These would need a replacement
(`integrated or core`) in vanilla copies.

**What reads core as a claim (B).** `cb_conquer_province`, `cb_fabricated_conquest` and
`cb_parliament_conquest`; culture buildings; HRE and `subject_return_land`; two AI values.
**The mod itself uses B for the Hundred Years' War:** `add_core = c:ENG` and `remove_core = c:ENG` in
`fao_hyw_effects.txt` (English claims in France, removed by the treaty), and three `is_core_of` checks in
`hundred_years_war.txt`. Removing B would break the HYW claim mechanics, not only vanilla.

**What players say** (see [PLAYER_WISHES_INTEGRATION_CONTROL.md](PLAYER_WISHES_INTEGRATION_CONTROL.md),
section 5): three threads ask to shrink or drop the core step (idea O1): integrated land should give most
of the control bonus (about +30% max control) so the second wait disappears. A pushback: EU4 cores cost
something and CK3 control recovers county by county after conquest. A Paradox forum thread from EU4 proposed
the same split we found: **cores for administration, claims for diplomacy**, kept as two separate things.
A Workshop mod (Integration Hotfix, for 1.3.x) does the soft version: integrated land gets +15% max control
and no assimilation penalty, "much closer to core territories", and treaties and subject penalties are
cheapened; it does not remove cores.

**Options.**
1. **Remove A, keep B (recommended).** Integrated land gets the control and separatism numbers of a core
   (a neutral static modifier override, no vanilla copy), and the core-gated vanilla rules read "integrated
   or core". No location needs a culture check any more. The claim list stays, and could be renamed
   "claim" in text so it no longer says "core". HYW claims and conquest wars keep working.
2. **Remove A and B.** Needs a replacement for how a country gets a legal reason for war on land (a
   claim system or a different conquest casus belli), and rewriting the HYW claims. A large design, on the
   scale of 0.9. Not recommended inside 0.8.
3. **Soft version only.** Make integrated equal to core in numbers and leave the names. Smallest change,
   and it does not touch vanilla copies.

**Risks of A.** Culture matters less: vanilla uses "only primary-culture pops grow" to slow foreign-culture
land; without A that brake goes unless kept on conquered and integrated land by a separate rule. The
bottleneck players mention (about 100 years) is conquered to integrated by cabinet action, which this does
not change; that is a separate item in section 9.

**This is a gameplay change and belongs to the second step.** The first step (the world-wide display)
does not depend on it.

## 11. Still to check in game (one short session)

1. The scale of `proximity` (0 to 100 or 0 to 1) and typical values at 110 map units from a capital.
2. Whether a location owned by a subject shows proximity from the subject's capital.
3. What happens to the overlord's cores when a country becomes a subject, and whether `integration_level = core` and `is_core_of` always agree.
4. Whether the Administration map mode can show text for a country tooltip line (section 6).
