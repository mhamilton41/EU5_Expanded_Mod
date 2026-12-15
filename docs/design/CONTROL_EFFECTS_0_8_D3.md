# 0.8 D3: control and integration effects (proposal)

Status: design proposal, the six choices answered by the owner (section 11, 15 Dec 2026). **Every number below is a
proposal**, not a measured value. Nothing is built, no script was changed, no game file was read for this document (the device was not
linked). Second step of [CONTROL_REWORK_0_8.md](CONTROL_REWORK_0_8.md) (D3). Inputs:
[VANILLA_CONTROL_FINDINGS.md](VANILLA_CONTROL_FINDINGS.md), [PLAYER_WISHES_INTEGRATION_CONTROL.md](PLAYER_WISHES_INTEGRATION_CONTROL.md),
[PLAYER_FEEDBACK_DEEP_RESEARCH.md](PLAYER_FEEDBACK_DEEP_RESEARCH.md), [PLAYER_REACTION_1_5_INTEGRATION.md](PLAYER_REACTION_1_5_INTEGRATION.md).
General-purpose rules: neutral files (`fao_` prefix, never `fao_hyw_*`).

## 1. What this solves (the owner's three complaints)

1. Integration needs cabinet members and takes about 100 years. -> Passive integration, 8 to 20 years.
2. England has poor control around Plymouth and near Scotland. -> Local anchors and softer terrain cost, so
   control does not collapse two or three jumps from London.
3. Land France conquers sits near 0 control and is useless. -> A conquest floor with a dated recovery
   schedule, finishing at the full integrated level.

**Basis.** Follow the passive, off-cabinet half of Paradox's 1.5 plan (progress by itself, cabinet only a
bonus, stable results). Do **not** copy Overextension (about 35 forum posters object, no lever to counter it)
or Paradox's times (25 to 100 years, about 20 posters object). Anti-blob protection comes from other places
(section 8), not from a punishment bar.

## 2. The design in one table

| Part | Today (vanilla 1.4.9) | Proposal | Needs |
|---|---|---|---|
| Integration speed | Automatic crawl (reported about 100 years early); cabinet action about 10 years | Automatic speed raised by script so same-culture, same-religion land takes about 8 years; cabinet stays as a bonus | Calibration in game |
| Duration by case | Culture and tradition | Four bands, 8 / 12 / 16 / 20 years (section 3) | Modifier names (device read) |
| Core step | Integrated, then core by culture majority | Integrated gets core's numbers; no second wait (section 6) | Approval if a vanilla copy |
| Conquered control | -10% max control, 0.5 separatism, about 0 far away | Floor modifier that fades with integration progress (section 4) | Calibration |
| Control recovery speed | Very slow (see 4.3) | Extra monthly control while conquered (section 4) | Calibration |
| Proximity | Per-jump loss, hard-coded | Softer terrain cost and local anchors (section 5) | Modifier names |
| Layer 2 penalty | `-10%` max control, French crown land only | Dropped (section 7) | Decision |
| Saved variables | - | **None.** Modifiers are chosen from live triggers (integration progress, proximity band) each pass | - |

## 3. Integration: speed and duration

**Rule.** Integration of conquered land runs by itself. The cabinet action stays in the game as an optional
accelerator; the mod does not remove or change it, so no cabinet slot is needed and none is forced.

**Time to integrate (proposal), by what the owner shares with the land's majority:**

| Case | Years (proposed) | Why |
|---|---|---|
| Owner's primary culture and religion | 8 | Same people, same church: it was already "yours" |
| Accepted culture, same religion | 12 | Known, tolerated |
| Same religion, foreign culture, or accepted culture, other religion | 16 | One difference |
| Neither culture nor religion | 20 | Two differences; still a lifetime, not a century |

Target range **8 to 20 years**, inside the owner's "about 10 to 20" (the 8-year band is the "own people" case).
For comparison Paradox's 1.5 dev build quotes 25 to 29 years (same/same) and about 55 (neither) to integrate.

**More speed (proposal), stacking on top and never below the band's floor of 6 years:**

- Province capital of the location is integrated already: +15% (land follows its town).
- Control above 50%: +10% (held land integrates faster; players asked for control to drive speed).
- Overseas beyond the vanilla distant-overseas distance (150 map units): -25% (see section 8).

**How it would be done (feasibility).** Vanilla has `global_integration_speed_modifier` (seen on the
`conquistador` subject type, +1.0 = +100%) and the location trigger `integration_progress`. A script pass
puts one location modifier from a short fixed list (`fao_integration_a` to `d`) on conquered land by
culture and religion band, comparing the location's majority culture and religion with the owner's primary and accepted ones.
The modifier value is `(vanilla years / target years) - 1`, which **cannot be written until the vanilla
rate is measured** (U1). Example only, assuming vanilla were about 100 years: 8 years needs about +1150%,
20 years about +400%.

**Era caveat.** Players report integration gets much faster in later eras ("1340 takes forever, 1430s about
4 years"). A flat multiplier would then give 1 to 2 years late in the game. Proposal: the list has an era
column and the multiplier is only applied up to the target; once vanilla alone is faster than the band, the
modifier is removed (stateless: compare the band's target with vanilla's own rate). If that is not
readable, ship a flat modifier for the first age only and let later ages fall back to vanilla (U1, U5).

## 4. Newly conquered land: control floor and recovery

### 4.1 What vanilla gives

Conquered: `local_max_control -10%`, `local_separatism +0.5`. Max control from proximity can be 0 or below
far from the capital. Patch 1.4 added a 10% control floor for **occupied** land only. Vanilla `conquered`
gives no way to hold land at a usable level; players report "0 control for 50 years".

### 4.2 The floor (proposal)

A location modifier `fao_conquest_floor_*`, applied to **conquered** land, adding `local_max_control` that
fades as integration progress rises, so it ends exactly when the land is integrated:

| Integration progress | Added max control (proposal) |
|---|---|
| 0 to 25% | +30% |
| 25 to 50% | +25% |
| 50 to 75% | +20% |
| 75 to 100% | +15% |

Net effect with vanilla's -10%: **+20% to +5%** over the conquered period. On integrated land the core
numbers take over (section 6): +20%, so there is no cliff at the status change.

Shaped by proximity so near land is not double-helped: if the location's proximity is already 40 or more
the modifier is halved; 60 or more, not applied. Land beyond the 150-unit overseas distance gets half of
every row. These are proposals; calibrate against observed max control at Plymouth and a French test region
(U2).

**Target the player should see** (this is what the numbers are tuned to, more reliable than the raw numbers):

| Land | Control reachable at year 2 | At integration |
|---|---|---|
| Own culture and religion, within about 150 units | 50% or more | 80% or more |
| Foreign culture or religion, same distance | 35% or more | 65% or more |
| Far (beyond 150 units) | 20% or more | 45% or more |

### 4.3 Recovery speed (proposal)

Vanilla `location_base_values` gives `local_monthly_control` only 0.0005 (0.6 points a year), and core/colonized
+0.001. **Inference, not verified:** if that is the whole growth rate, land takes decades to climb, which
matches the "0 control for 50 years" complaint. If true, the floor alone would not fix it, because control
would still move toward the new max very slowly.

Proposal: while conquered, `local_monthly_control` of **+0.008** (about 10 points a year: 50% in about 5
years, 80% in about 8). Fading with the same progress bands (+0.008, +0.006, +0.004, +0.003). On integrated
land the vanilla core value (+0.001) applies. Calibration needs one observed control curve (U3).

## 5. Proximity: softer decay and local anchors

Vanilla (read): proximity starts at 100 in the capital and loses a cost per jump (hills -0.25, mountains
-0.5, forest -0.25, woods -0.125 and so on), roads cut it, and buildings can be proximity sources. The max
control from proximity is `proximity_to_capital` (+0.75 scaling). The formula itself is hard-coded.

### 5.1 Softer terrain cost (proposal)

Give every country a modifier that halves the terrain and vegetation cost of a jump (the country modifiers
`<topography>_proximity_impact` exist). Expected effect: mountain and moorland land near the capital (Devon,
the Welsh and Scottish marches, Alpine and Pyrenean edges) stops falling off a cliff. Proposal value: -50% on
`mountains`, `hills`, `wetlands`, `plateau`, `forest`, `woods`, `jungle` impacts; flatland unchanged.
Whether these modifiers are percentages of the cost or flat steps is unknown (U4).

### 5.2 Local anchors (proposal)

Top idea in the research (6 threads): towns and seats of local government hold the land around them. Three
parts, all through location modifiers selected by script:

| Anchor | Proximity source (proposal) | Condition |
|---|---|---|
| Province capital that is a city or bigger | 45 | Location is **integrated** or better (a conquered town cannot anchor) |
| Location with a fortress and a garrison building | 35 | Integrated or better |
| Subject's own capital | Already 100 (vanilla: subject land is measured from the subject's capital) | - |

Reference values: vanilla capital 100, historical capital 80, unique buildings 60 to 75. The anchor value is
below those so the capital still matters. The condition **integrated or better** is the anti-blob brake: land
must be won, then settled, before it supports its neighbours. Why this answers Plymouth: Exeter or Plymouth
become sources, so Devon no longer depends on the long road from London.

**Interaction with the 0.1 layers.** If layer 1 and 2 later move from distance to proximity (D2), anchors
would push far land into layer 1. **Decided: layer 1 vs 2 stays map distance from the capital** and
the later proximity switch of D2 is dropped. The anchors improve control without redefining the tier list.

## 6. What the old core bonuses become (D4)

Vanilla core status gives max control +20% (integrated +5%), monthly control +0.001, no separatism, no
assimilation penalty, and only primary-culture pops grow. D4 decided: remove the core status, integrated
gets what core gives, claims stay (renamed "claim" in text).

| Core bonus | Becomes (proposal) |
|---|---|
| Max control +20% (integrated +5%) | Integrated +20% |
| `local_monthly_control +0.001` | Integrated +0.001 (plus the 4.3 schedule while conquered) |
| No separatism | Integrated: no separatism |
| No assimilation penalty | Integrated: none |
| Only primary-culture pops grow | Not carried over (the brake goes with D4) unless kept by a separate decision |
| Vision when occupied | Not important; not carried over |
| Cultural gate (primary or accepted culture majority) | Gone: integrated is the end of the road |

**Two ways to do it (feasibility, for the owner to choose):**

- **A. Override the numbers.** A neutral static modifier file overrides integrated to the core values. The
  vanilla file is `integration.txt` (small); a full-copy override is a vanilla copy (needs a reviewer) and
  keeps any later patch changes out. Core status then still exists in vanilla's ~40 gates
  (`integration_level = core`, such as unit unlocks and some buildings and cabinet actions) and would need
  each of them edited to "integrated or core", which means many vanilla copies. Heavy.
- **B. Promote at once (recommended; the owner chose A instead, see section 11).** A yearly (or event-driven) pass sets every integrated location to
  `core` with `change_integration_level`. Core stays as an internal status so no vanilla gate breaks, and the
  mod's text relabels "Core" to "Integrated" in the UI. No vanilla file is copied. Unknowns: whether
  `change_integration_level = core` also adds to the claim list `is_core_of`, and whether the cost of the
  world pass is acceptable (U6, U7). If it adds to the claim list the effect is the same as vanilla (a core is
  a claim), which is fine.

The Hundred Years' War claims (`add_core = c:ENG`) are untouched by either path. Claims stay a separate
list. Cores that vanilla expires for wrong culture (`SCRIPTED_CORE_DURATION_YEARS 100`) are a vanilla rule
for claims only and are not changed here.

## 7. The -10% layer 2 rule

`fao_weak_control_2` (-10% max control on French crown land in layer 2) works against the goal now that
anchors and the floor exist. It is also France-only and never applied to England, so it is not the cause of
Plymouth or Scotland. **Recommendation: drop it.** Local administration then shows its character in the tier
list and the map mode, and through the anchors (layer 2 land gets local seats), not through a penalty.
Alternative: keep it France-only as a flavour rule (little reason), or generalise it (-10% for everyone's
layer 2, which fights the floor). Dropping it removes one saved-state modifier and its refresh code.

## 8. Anti-blob and AI

- **What stops easy blobbing without Overextension:** the floor ends at integration; anchors need integrated
  land; distant (overseas, 150 units) land gets half the floor, half the anchor, and -25% integration speed;
  claims are untouched, so war still needs its cause; the cabinet is not required but integration is not
  instant either (8 to 20 years).
- **AI:** every rule is a passive modifier or a pass over all countries, so the AI gets it with no AI code.
  Result: the AI holds conquests better too. This helps weak AI nations recover and lets strong ones snowball
  a little more; the world-wide result is for the Step 0b observer runs to check.
- **The release-and-annex loophole** (release a subject, annex later): not changed here.
- **Hundred Years' War:** English land in France becomes easier to hold (8 to 20 years instead of a century).
  That could make English conquests stick more than they did. Watch it in testing; the allegiance and
  independence rules (0.9) are the counterweight. No HYW-specific change.

Principle check: did something like this happen (yes, conquered land was administered through local seats and
settled in a generation, not a century); does the mechanic represent the reason (local seats hold land;
floor ends with settlement); is it an interesting decision (which towns to integrate first, where to place
the anchors); can the AI use it (yes, passive); are other outcomes possible (yes, lost land is still lost to
war).

## 9. What it changes in 0.1 and the files

- **0.1 layer 5** (conquered) becomes much shorter. The map mode and `fao_conquest` refresh still work; layer
  5 land passes to layer 2 in 8 to 20 years instead of a century.
- **Layer 2 -10%** removal (section 7): `fao_weak_control_2` and its refresh lines in `fao_effects.txt`.
- **No change** to layer 1 vs 2 (stays distance, section 5.2 recommendation) or layer 3 vs 4 (vanilla level, D5).
- **New files (neutral, none yet):** `fao_integration.txt` (scripted effects and triggers) and a new
  `fao_control_modifiers.txt` (the modifier lists), plus localisation. No existing `fao_hyw_*` file is touched.
- **Vanilla copies (path A, decided):** `integration.txt` and every file with a core gate (list from U9).
  Reviewer required, hashes in `docs/CODE_MAP.md`. The map mode copy is not affected.
- **Docs when built:** `docs/CODE_MAP.md`, `docs/BEHAVIOUR.md`, STATUS.md.
- **Saved variables: none.** This is a firm design aim; if a per-location timer proves necessary (instead of
  integration progress) it needs the owner's approval first.

## 10. Hidden unknowns (device read or in-game test needed before building)

| # | Unknown | Status (device read 15 Dec 2026, see [VANILLA_INTEGRATION_FINDINGS.md](VANILLA_INTEGRATION_FINDINGS.md)) |
|---|---|---|
| U1 | Vanilla automatic integration rate by era | **Answered in part.** There is no automatic integration; it is a cabinet action. The base rate is hard-coded, only modifiers are readable (`province_integration_speed` 1.0 on the action, `local_integration_speed_modifier`, `global_integration_speed_modifier`). One in-game measure still needed. |
| U2 | What max control the sample land really has (Plymouth, a French conquest) and the actual proximity there | Open, in game (0.8 section 11 checks) |
| U3 | Real control growth per month toward max | Open, in game |
| U4 | Names and form of the proximity modifiers | **Answered.** Country `<topography>_proximity_impact`, percent of the jump cost, negative lowers it (vanilla uses -0.2). No vegetation impact modifier and no global proximity modifier found. `local_proximity_source` is a location modifier, so anchors can be modifiers. |
| U5 | `integration_progress` scale and whether it can be read on conquered land | **Answered in part.** 0 to 100 (province average 0 to 1). Vanilla script writes progress without a cabinet action. Whether it can be written on any conquered land: one console test. |
| U6 | `change_integration_level = core` effect on the claim list; on_action when a location becomes integrated | **Answered in part.** No on_action for it (only personal-union removal). Claim effect still open, console test. |
| U7 | Cost of a world pass | Open, in game |
| U8 | Whether `proximity` on a location is live and modifier changes feed back | Open, in game |
| U9 | Files with `integration_level = core` gates | **Answered.** 206 uses in 61 files (50 in 18 non-event files, 156 in 43 event files). Only 5 gameplay files need an edit to accept integrated land. See findings section 5. |

**Consequences for the plan (owner to decide):** (1) passive 8/12/16/20 years cannot be a speed modifier, because
vanilla integration is a cabinet action; a monthly script pass adding `change_integration_progress` is the
route that works, or the action is kept and only sped up. (2) Path A as decided would touch 61 files; a
smaller path A (override `integration.txt` plus the 5 gameplay gate files) gives the same effect. Details in
the findings file, sections 5.3 and 8.

Order of work if approved: device read (U1, U4, U5, U6), then a build limited to integration speed, then the
floor and recovery, then anchors, calibrating each in game. All changes use only the game's existing
systems.

## 11. Decisions (owner, 15 Dec 2026, card taps)

All six choices are answered. Numbers stay proposals until calibrated in game (U1 to U8).

1. **Target times: 8 / 12 / 16 / 20 years** (section 3).
2. **Conquest floor: as proposed**, +30% fading to +15% (section 4.2).
3. **Anchors: both**, integrated province capitals (source 45) and fortified locations (source 35) (section 5.2).
4. **Core numbers: path A, override the numbers and edit the gates** (section 6). This is not the recommended
   path B. Consequences: a full-copy override of the vanilla `integration.txt` and edits to about 40 vanilla
   gate uses of `integration_level = core` (to "integrated or core"), spread over several vanilla copies.
   That is a rewrite of vanilla copies, so **a reviewer is required**, each copy is listed with hashes in
   `docs/CODE_MAP.md`, and the work should be a separate build step after the integration speed and floor.
   Before building: list every gate file with a device read (new unknown U9), because each patch of the game
   can change them and the copies must be rebased.
5. **Layer 2 -10%: dropped** (section 7).
6. **Layer 1 vs 2: stays on map distance.** The later proximity step of D2 is dropped (section 5.2).

**Device read done 15 Dec 2026** ([VANILLA_INTEGRATION_FINDINGS.md](VANILLA_INTEGRATION_FINDINGS.md)): U4 and U9 answered, U1, U5, U6
in part. Two findings need an owner decision before building (section 10, consequences). Still open and needing the game: U1
rate, U2, U3, U5 write test, U6 claim test, U7, U8.

**Owner answers to the two findings of the device read (15 Dec 2026, passed on by the coordinator).**

7. **Integration runs by a monthly script pass, not a speed modifier and not the cabinet.** Vanilla integration
   is a cabinet action with a hard-coded rate (findings, section on integration), so the 8 / 12 / 16 / 20 year
   targets are reached by a script that advances integration progress for land that qualifies, once a month.
   No cabinet action is needed from the player.
8. **Core numbers: the smaller path.** Override `integration.txt` (the static modifiers, so integrated land gets
   core's numbers) and edit the five gameplay files that gate on `integration_level = core`:
   `estate_buildings`, `event_only_buildings`, `aptekarsky`, `peasant_labor_rights_action`,
   `study_institutions`. The event files (156 of the 206 uses) are left alone. A reviewer is still required,
   and the copies go into `docs/CODE_MAP.md` with hashes.

Build order is unchanged: step 1 is the world-wide display (the Administration map mode, no gameplay change);
integration speed, the conquest floor, anchors and the core override are later steps in their own threads.
