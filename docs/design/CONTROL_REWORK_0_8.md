# 0.8 Control, proximity and cores: design draft

Status: draft for discussion (15 Dec 2026). D1 decided: display first. Nothing is built. No script was changed.
Goal (owner): the whole world follows the five-layer relationship tier list from 0.1, and the player can
see it. General-purpose, so any code goes in neutral files (CLAUDE.md rule), never in `fao_hyw_*`.

## 1. What could and could not be read

- **Read:** this repository, including the vanilla copy of `map_modes.txt` (it has the vanilla
  `control`, `missing_control`, `max_control`, `proximity` and `integration` map modes).
- **Now read (15 Dec, D7 done):** the vanilla game folder. Results and corrections are in
  [VANILLA_CONTROL_FINDINGS.md](VANILLA_CONTROL_FINDINGS.md). Section 3 below was written before that read;
  where the two differ, the findings file wins (integration has four statuses, not three; proximity is
  measured from the owner's capital).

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

## 3. How vanilla works (written before the read; see the findings file for the verified version)

- **Control** is a per-location value that moves toward a **max control**. Low control cuts tax, slows
  integration and raises separatism. The capital is always full.
- **Proximity** is how reachable a location is from the owner's capital. It falls with distance and
  rises with roads, ports and rivers. It feeds max control and integration speed. Vanilla has a
  proximity map mode with lines to the capital.
- **Integration level** has three steps: conquered, integrated, core. Core gives the most control and
  stability and lets only accepted cultures grow. Coring is a cabinet action for integrated land.
- **Subjects** hold their own land with their own capital, so the overlord does not pay proximity for it.
  (To verify: whether the overlord keeps cores on land its subject owns, and whether control and
  proximity in subject land are measured from the subject's capital or the overlord's.)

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
| Realm | Hard-coded tags | The owner's top overlord (a trigger to be confirmed in 1.4.9 script) |
| Layer 1 vs 2 | 110 map units from the capital | Vanilla proximity above a threshold, if script can read it; else distance scaled to the realm (decision D2) |
| Layer 3 vs 4 | Fixed list of subject types | A list of every vanilla subject type, each assigned 3 or 4 (decision D5) |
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
- **D2. Layer 1 vs 2 rule.** Vanilla proximity, or map distance (scaled to realm size). Recommended:
  proximity, because roads and ports then count; needs the device step to check script can read it.
- **D3. Control effect, if any.** None / -10% max control on layer 2 for every country / a fuller table
  (layer 1 bonus too). Recommended: decide after D1 is built and seen.
- **D4. Cores.** Leave vanilla and only show who holds the core / strip an overlord's cores on layer
  3 and 4 land. Recommended: leave vanilla until the device step shows what vanilla does.
- **D5. Subject types.** Which vanilla subject types are layer 3 and which layer 4, including dominions.
  Needs the list from the device step; a proposal will follow it.
- **D6. Storage.** Live in the map mode (recommended) or saved variables as today.
- **D7. Device step.** Done 15 Dec: see [VANILLA_CONTROL_FINDINGS.md](VANILLA_CONTROL_FINDINGS.md).

## 9. Read-only device step (to confirm section 3)

Under `...\Europa Universalis V\game` (read only, nothing written): `common/subject_types`,
`common/static_modifiers` and `common/script_values` for control and proximity numbers, `common/defines`
(proximity, control, integration), `common/location_ranks` or the integration-level definitions, the
cabinet action for integrating a province, and the game's script docs (`script_docs` folder in the
Documents folder, if present) for the triggers `proximity`, `control`, `max_control`, `is_core_of`,
and the top overlord. Goal: a one-page list of what exists, so the proposals above can be made exact.
