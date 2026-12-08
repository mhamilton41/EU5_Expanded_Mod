# Development log

## Current handoff (7 Dec 2026)
**Work completed**
- Release tidy-up: NOTES.md rewritten, version 0.5.0, new short description, vanilla file hashes recorded.
- Looked into the two cosmetic issues (no change made).
- Claude Code workflow: CLAUDE.md, developer and reviewer agents, this log.

**Files modified:** NOTES.md, .metadata/metadata.json, CLAUDE.md, .claude/agents/developer.md,
.claude/agents/reviewer.md, DEVELOPMENT_LOG.md. No game script changed.

**Decisions:** NOTES.md holds current state; this file holds history. Git 2.56 is installed and the
mod is a local repository (no remote). Tasks are classed simple, medium, complex or high-risk (CLAUDE.md).
Review a week of usage before adding any more tooling.

**Outstanding tasks**
0. Workflow trial done: war-name override on branch `task/war-names`, reviewer approved and passed
   the in-game test on 7 Dec 2026 (new 1337 campaign as France). Merged into `main` with the user's
   approval. Simple low-risk changes are now never delegated (CLAUDE.md).
   Verified in the same test: Unconditional Surrender is blocked in a Hundred Years' War war.
   This is the mod's intended behaviour (`blocks_unconditional_surrender`), not a bug.
   Next priority: development efficiency. First step done: "Testing reference" in CLAUDE.md.
   Found: agent shells did not have git on PATH and the reviewer believed there was no repository,
   probably because the app was started before Git was installed. Restart the app.
1. REPLACED (user, 7 Dec 2026): the war 1 white peace is dropped for a treaty favouring France, a
   20-year truce and an England-only revenge chain (see NOTES.md). Built on
   `task/french-war1-treaty`, reviewer approved, NOT tested in game, NOT merged. Test it on that
   branch (it is checked out), then merge only with the user's approval.
2. Approved in-game playtest, run directly with no agents. Record any failure here before
   investigating it; change gameplay scripts only for a genuine bug.
   a. War 3 treaty pop-up, "The Dual Monarchy's Frontier" (event fao_hyw.4, option "So it is
      agreed"): wording, option and information shown.
   b. It appears at the right moment (after England wins war 3), and the land and subject changes
      it describes have happened on the map.
   c. Contested-country stripes mark the correct countries.
   d. Independence button is greyed out when independence should be unavailable.
3. After testing passes: make a release copy without `.claude/`, `CLAUDE.md`, `DEVELOPMENT_LOG.md`
   and `.git/`, keeping all mod files and metadata. Don't upload until the user has reviewed it.
4. No new features until the existing war has been tested.
(War-name rename: merged, see 0.)

**In-game test, 7 Dec 2026 (`task/french-war1-treaty`, testing only, no script changes)**
Task 2 (a-d) is done and passed (stripes note in NOTES.md). The war 1 treaty, the Brittany revenge
chain and both revenge war results passed. Failures A-D are listed in NOTES.md. Not merged.
Console shortcuts used: countdown set by hand, gold added for England, wars won with
`occupy_war_enemies`. Enter console commands one at a time (a multi-line paste runs as one).
Save games were copied to `save games backup 2026-12-07` beforehand.

**Known issues:** see NOTES.md.

**Next steps:** the user decides on failures A-D, then whether to merge.

---

Older entries follow, oldest first. Later entries replace earlier ones.

# French Administrative Overhaul - v0.1 notes

Built against EU5 1.4.9 vanilla files. NOT yet tested in game.

## What it does
- Sets fao_relationship and fao_tier on owned locations in france_region and flanders_area.
- Shows both as location modifiers with no economic effects.
- Re-checks on ownership change, subject type change, and yearly while FRA exists.
- Needs a new campaign.

## Static check against vanilla 1337 setup (Python re-implementation, not the engine)
461 owned locations (18 unowned mountains/lagoons skipped).
Relationship: royal 163, appanage 69, aut. duchy 27, aut. county 22, vassal 74, foreign 24, outside 82.
Tier: none 106, t1 123, t2 51, t3 148, t4 18, t5 15.

## Differences between the design document and vanilla / history
- Normandy: vanilla NRM is an appanage (21 locations). John, son of Philip VI, held it from 1332.
  The design table's "Royal Domain" should change. Tier kept at 3.
- Aquitaine is tag AQN, a fiefdom of ENG (20 locations).
- Bordeaux is English-held in 1337, Dijon is Burgundian: neither can start as a royal centre.
- Calais starts under Artois (ARS).

## My placeholder choices (change in fao_set_start_tier / fao_classify_relationship)
- Other royal domain: now set by zone (see Administrative zones). Lille, Douai, Tournai: 2.
- Burgundy duchy, Bourbonnais, other appanages: 2. Other vassals: 1.
- Autonomous duchy = BRI only. Autonomous county = FLA, NEV, RET, FOI.
- Foreign-held: tier 0. Entering the realm from outside: tier 1.
- Montpellier (MLL) and Jersey (ENG) fall under foreign-held; Jersey is debatable.

## Open items
- Imperial Flanders (e.g. Aalst) is not yet separated from Crown Flanders.
- Tier is really "royal reach", not local administrative development. If the two must be
  independent (sections 2 and 3), add a second variable.
- v0.2: vanilla Control already limits tax base by location. Stacking 15-100% retention on it
  would penalise twice; prefer modifiers to max control.
- v0.5-0.7: vanilla already has a Hundred Years' War situation, a claim-French-throne peace
  treaty, appanage subject type and French events. Extend these rather than duplicate.

## Aquitaine (added after v0.1, partly tested in game 2026-12-05)
- At game start AQN stops being an English fiefdom, becomes a French subject of type
  fao_french_fief_union, and is put in a union with England. New campaigns only.
- Homage ends on the vanilla confiscation (hundred_years_war.202) or an England-France war.
  AQN then returns to the vanilla English fiefdom. Stripes stay while England holds it.
- While homage lasts, England receives no subject payment from AQN.
- in_game/gfx/map/map_modes/map_modes.txt is a full copy of the 1.4.9 file with one block
  added to the terrain and political map modes. Rebuild it after any game patch.
- Ponthieu (owned directly by England) is not changed.
- Confirmed in a new 1337 campaign: French overlordship, English-Aquitainian Union with
  Edward III, Foreign-held Fief label, stripes on the Political map mode.
- Not yet confirmed: Terrain map mode stripes, the redder England band, the two added
  subject text lines, confiscation / war behaviour, union surviving monthly ticks.
- Seen: Aquitaine's loyalty to France starts at about 43%. France still gets the vanilla
  buttons to change Aquitaine to appanage, fiefdom or vassal status.

## Subject rules (not yet tested in game)
- Loyalty penalty: direct subjects of France only. -50 loyalty_to_overlord if in a personal
  union that does not include France. Marriage unions are not counted.
- War limits: involved = England, France, their allies, anyone in a Hundred Years' War war,
  and everyone below any of those.
- While the situation is active, involved subjects cannot declare independence (or resist
  annexation by war), or create, join or stay in an independence movement.
- The 160% strength rule covers subjects of England, France and any country that has taken
  a side (variable fao_hyw_veteran, set monthly), before and after the war.
- Scripted event wars bypass casus belli rules and are not covered.
- casus_belli/independence.txt, casus_belli/resist_annexation.txt and
  international_organizations/independence_movement.txt are full copies of 1.4.9 files with
  lines marked FAO. Rebuild them after any game patch.

## Administrative zones (not yet tested in game)
France still owns all of its 1337 land. Zones follow the game's areas (fao_set_zone).

| Zone | Locations owned by FRA in 1337 | Start tier | Max control |
|---|---|---|---|
| 1 Royal core (Ile-de-France, Orleanais) | 33 | 5 / 4 | no penalty |
| 2 Champagne | 26 | 3 | -5% |
| 3 Picardy (+ Lille, Douai, Tournai) | 13 | 3 (the three towns 2) | -5% / -10% |
| 4 Poitou and Saintonge (+ Loudun) | 17 | 2 | -10% |
| 5 Auvergne and Limousin | 21 | 2 | -10% |
| 6 Lyonnais and Macon | 6 | 2 | -10% |
| 7 Languedoc | 26 | 2 | -10% |
| 8 Southwestern marches (+ Tarbes, Saint-Gaudens) | 21 | 1 | -20% |

- Zone and tier values are my choices (design table only gives Champagne 3-4 from this list).
- Penalties (fao_weak_control_1..3) apply only while FRA owns the location. This is the first
  economic effect in the mod and stacks on vanilla distance-based control: watch for it
  being too harsh before adding revenue-by-tier.
- New map mode fao_royal_administration (government category): zone colours, tooltip with
  zone and tier, legend. Appended to the map_modes.txt copy; icon copied from integration.dds.
- Needs a new campaign: start tiers are only set on locations that have no tier yet.

## Administration map mode (replaces "Royal Administration")
Colours every covered location by its tier, for the French and English realms.
Internal key is still `fao_royal_administration`. Colours replace the old French zone colours;
zone names remain in the tooltip. It does not appear in the Government list of the map mode
picker; find it with the picker's search.

| Tier | Colour | English 1337 starting values |
|---|---|---|
| 5 Direct | dark blue | home counties, including London |
| 4 Strong | light blue | East Anglia, Midlands, West Country |
| 3 Shared | teal | northern England, Cornwall, Principality of Wales |
| 2 Influence | yellow | Lordship of Ireland, Durham, Chester, Lancaster, Aquitaine, Ponthieu, Jersey, Berwick |
| 1 Local | orange | Welsh marcher lords, Irish lords, other subjects |

These English values are a first proposal; edit `fao_set_english_start_tier`.
A location that moves to the other crown (conquest or defection) drops to tier 1; leaving both
realms gives no tier. English tiers are labels only (no control penalties).
Other realms: add the region to `fao_audit_realms` and the two on_actions filters, add a realm
value and a start-tier effect.

Running campaigns get the English tiers at the next monthly tick. New colours need a game restart.

Tested in the running campaign (colours not yet, they showed as magenta before a restart):
tooltips for Reigate (5), Northampton (4), Carnarvon (3), Castelnau (contested, 2),
Carhaix (1), and independent Irish land (not covered).

## Subject rules: later changes
- The -50 loyalty penalty applies only to a French subject whose union includes England or a
  country not involved in the Hundred Years' War. A union with another English-side participant
  is therefore exempt. Seen in game on Aquitaine and Mortain.
- Fixed: Aquitaine's homage to France now ends when the Hundred Years' War is active or France
  and England are at war (vanilla's confiscation variable cannot be detected). Seen in game.

## Phased Hundred Years' War (written, NOT yet tested in game)
Code: scripted_effects/fao_hyw_effects.txt, events/fao_hyw_events.txt, peace_treaties/fao_hyw_peace.txt.
Vanilla files overridden (rebuild after patches): casus_belli/hundred_years_war.txt,
situations/hundred_years_war.txt, peace_treaties/claim_french_throne.txt,
generic_actions/hundred_years_war.txt.

| War | Historical winner | Result when they win | Truce |
|---|---|---|---|
| 1 (phase 1) | England | greater Aquitaine and Calais; phase ends | 108 months |
| 2 (phase 2) | France | Aquitaine cut to the Gascon coast; Calais stays English | 120 months |
| 3 (phase 2) | England | Normandy, Brittany, Maine, Paris, Picardy, Champagne; Burgundy allied; phase ends | 60 months |
| 4 (phase 3) | France | French victory | |

- The same side winning two wars in a row wins everything (England: union with France as senior
  partner; France: English vassals in France become French, Normandy annexed, England keeps only
  Calais and loses its cores in France). Because history alternates, the only possible white
  peace is a French win in war 1.
- No surrender or negotiated peace; the war ends by script, checked monthly, at 99.5 war score (scale -100 to 100).
  Battles can give up to 75% so that 100% is reachable.
- Phase end: contested fiefs become a plain shade of England. One month before the truce ends
  "The French Tear Up the Treaty" restores the stripes.
- When a truce ends the historical winner of the next war declares it (a player gets the CB).
- Disabled: claim French throne treaty, papal mediation, the location-count victories and the
  dated stalemate (the Reformation-age stalemate remains).
- Land lists and truce lengths are first proposals; edit in fao_hyw_effects.txt.

### Test results, 5 Dec 2026 (new campaign, save `fao_before_test` made before the war)
- War started by console: OK.
- White peace: blocked (tooltip: CB does not allow white peace).
- Tribute offer: blocked (requires the "Fought to the End" treaty).
- Unconditional Surrender button was still offered (after 12 months). Added `blocks_unconditional_surrender = yes` to both CBs. NOT yet verified in game.
- Administration map mode colours show correctly after restart.
- Still untested: 100% war score resolution, treaty land changes, contested colours, truce countdown and tear-up event, double-win endings.

## Administration layers (5 Dec 2026) - replaces all earlier tier notes and tier tables
Layers are worked out from the current situation (no stored start tiers).
| Layer | Rule | Colour |
|---|---|---|
| 1 Direct control | crown-owned, within 110 map units (about 180 km, one week on foot) of the capital | royal blue |
| 2 Local administration | other crown-owned land; English crown land outside Great Britain | light blue |
| 3 Semi-autonomous region | direct appanage, fiefdom or dominion of FRA/ENG (and the Aquitaine homage type) | teal |
| 4 Autonomous region | vassals and everyone further down | gold |
| 5 Military control | integration level "conquered" (any owner in the two realms) | orange |
- Dominions placed in layer 3: the game gives them the overlord's ruler and little independent diplomacy. Awaiting user's agreement.
- Durham, Chester and Lancaster are vassals in the game setup, so they show as layer 4.
- Control penalty: only French crown land in layer 2 (-10% max control). Zones are now tooltip names only.
- Estimated 1337 crown land: FRA 48 direct / 112 local / 3 military; ENG about 75 / 59 / 1 (computed from map positions, not read in game).
- Recalculated yearly, on owner or subject-type change, and monthly when conquest status changes.
- NOT yet verified in game.
- Editing script files while EU5 was running was followed by a crash (20:34, access violation). Edit with the game closed.

## Fix, 5 Dec 2026 (game closed)
- `fao_hyw_check_war_score` in `fao_hyw_effects.txt` used `value >= 0.995`, but war score runs from -100 to 100, so almost any lead ended the war. Both checks (ENG line 59, FRA line 64) now use `value >= 99.5`.
- NOT yet verified in game. Retest with save `fao_war4` (tag FRA, occupy_war_enemies, run_months 1) and check the war does not end early, then that it ends at full war score.
- Still untested: French victory ending, wrong-winner white peace, 60% rule and independence block, pop-ups for the war 2-4 treaties.

### Retest, 7 Dec 2026 (new campaign as France, 1 April 1337, 99.5 fix loaded)
- War 1 started by console: `effect fao_hyw_init = yes`, `effect fao_hyw_start_next_war = yes` (only gave England the casus belli and removed the truce), then `effect c:ENG = { declare_war_with_cb = { target = c:FRA type = casus_belli:cb_hundred_years_war } }` (war declared).
- 1 month at +0% score: war continued (OK, but this would also have passed with the old bug).
- `occupy_war_enemies`: France showed +100% right away. Then ran `run_months 1` twice (to 1 June, then 1 July), re-running `occupy_war_enemies` before the second: the war score showed +99% at both checks and the war did NOT end.
- Open question: either the score drifts just below 99.5 before the monthly check (English retaking land: "We lost the occupation of Chippenham"), or 99.5 is not reachable. Not resolved. Next: read the exact score (not the rounded UI value), or run `occupy_war_enemies` right before the 1st of the month, or test with a lower threshold such as 99.
- Brittany appanage event declined and Robert d'Artois event "ill-advised" chosen during the test (test game only).

### Diagnosis, 7 Dec 2026 (same test game, 17 July 1337)
- Checked live from the console with `effect c:FRA = { ... if = { limit = { war_score_in_war ... value >= X } add_gold = N } }` (the console lists gold gains, so it shows which checks passed).
- `situation:hundred_years_war` is active and `fao_hyw_at_war` is true, so the monthly hook runs. The 99.5 syntax and scale are fine.
- Mid-war, after the earlier occupations: score >= 90 and >= 99 passed, >= 99.5 failed (score between 99 and 99.5).
- Straight after `occupy_war_enemies`: >= 99.5 passed. So the score reaches 99.5 for a moment, then slips below it before the monthly check.
- Conclusion: nothing is broken in the script. A threshold of 99.5 is too tight for a check that only runs once a month. Candidate: `>= 99` (or lower), edited with the game closed. NOT yet applied.

## Daily war score check, 7 Dec 2026 (game closed; NOT yet tested in game)
- Reason: the monthly check can miss the moment the score is at 99.5 or more (it was measured between 99 and 99.5 at each monthly check). Threshold stays 99.5.
- EU5 has no daily or weekly country pulse, so the check reschedules itself with `trigger_event_non_silently = { on_action = fao_hyw_daily_watch days = 1 }` (documented on the EU5 wiki, On_action page).
- `fao_on_actions.txt`: new on_action `fao_hyw_daily_watch` (runs `fao_hyw_watch_tick`), and `fao_on_pre_war_declared` now also calls `fao_hyw_watch_start` for England/France wars.
- `fao_hyw_effects.txt`: new effects `fao_hyw_watch_start` (sets global variable `fao_hyw_watching`, schedules the first tick for tomorrow) and `fao_hyw_watch_tick` (scope c:FRA: while the situation is active, the war is on and `fao_hyw_over` is not set, runs `fao_hyw_check_war_score` and schedules the next day; otherwise clears `fao_hyw_watching` and stops). The monthly hook also calls `fao_hyw_watch_start` as a safety net (does nothing if already running).
- Costs nothing outside the war. Only one country, two triggers per day.
- To check after a restart: start a NEW game (scripts load at game start), start war 1, then `occupy_war_enemies` and `run_months 1`. The war should end within a day of reaching 99.5, not at the next monthly pulse. Look in the console for errors on the first day after the war starts, and use the Errors tool in the toolbox.
- Backups of the two original files are in the Linux scratch folder, not in the mod folder.

### Test of the daily check, 7 Dec 2026 (new campaign as France, game restarted with the new files)
- Started war 1 on 1 April 1337 with `effect fao_hyw_init = yes` and `effect c:ENG = { declare_war_with_cb = { target = c:FRA type = casus_belli:cb_hundred_years_war } }`. Errors panel count was 13 before and after the declaration, and still 13 after the war ended (no new errors from the daily check).
- The situation only became active after the Robert d'Artois event was settled; at 1 July 1337 the console showed: situation active, at war, `fao_hyw_watching` set (the monthly hook restarted the watcher once the situation was active).
- 1 July: `occupy_war_enemies`, then `run_months 1`. The war ended on 2 July 1337 (one day later, not at the 1 August monthly pulse). Popup "White Peace! England has won!" (vanilla white peace wording), then the mod's event "An Inconclusive Peace": "The war ends in a white peace. Neither crown has gained anything." = wrong-winner white peace works for a French win in war 1.
- After the peace (console check): not at war, `fao_hyw_watching` cleared (watcher stopped), `fao_hyw_countdown` set, `fao_hyw_settled` and `fao_hyw_over` not set.
- Passed in game now: daily check, 99.5 threshold at the moment of the check, wrong-winner white peace.
- Note: the vanilla white peace popup says "England has won!" even though France had the score. Cosmetic.
- Still untested: the countdown to war 2 and the rest of the chain with the daily watcher, French victory ending (wars 2 to 4), 60% rule and independence block, pop-ups for the war 2-4 treaties.

## Log review and French victory test, 8 Dec 2026

Log review (error.log and older, Documents\Paradox Interactive\Europa Universalis V\logs):
- The mod produces no script errors.
- Vanilla errors "add_casus_belli ... invalid CB that will expire immediately: common/on_action/_hardcoded.txt:1120" appear when a war ends. They also appear in error.5.log, which is from before the daily check, so they are not caused by it. Cause not identified (install folder is read-only). Appears harmless.
- Other noise: Intel driver assertion, 16 GB RAM warning, Byzantium/Trebizond invalid bureaucracy, missing audio events, console typos.

French victory test (save fao_war4, 3 Jan 1338, played as FRA, step 4, last = 1):
- `occupy_war_enemies`, then one month. First attempt: the save predates the daily check, so no watcher ran during the first month and the score had slipped to +99%; the war was still on. Not a bug in the new code. The monthly safety net had started the watcher by then.
- Re-ran `occupy_war_enemies` with the watcher running: the war ended within days.
- Result checked with console diagnostics: fao_hyw_over set, no countdown, no settled flag, Normandy (NRM) no longer exists, England holds no French-region locations except Calais (and Jersey), no English subjects left in the French region, truce between ENG and FRA in place.
- The "White Peace" log line is the mod's own way of ending the war (white_peace, then the winner effects), not a wrong outcome.

## Chain test (wars 1 to 4) and subject rules, 8 Dec 2026

Run from the 1 April 1337 save, switched to England with `tag ENG`. The Robert d'Artois flag was set by hand and the vanilla event then fired for England (defiant option). Countdowns were shortened with `set_global_variable fao_hyw_countdown = 2`.

War 1 (England wins):
- The war ended the day after `occupy_war_enemies`. The treaty of 1360 event showed ("So it is agreed").
- Checked: step = 2, last = 1, settled flag, countdown set, Calais English, truce in place, watcher cleared.
- Note for console use: declare with `declare_war_with_cb = { target = c:FRA type = casus_belli:cb_hundred_years_war }`. With `cb =` instead of `type =` the game starts a no-casus-belli war, which the mod (correctly) ignores. I did that once by mistake and ended it with a white peace; it did not affect the mod's state.

War 2 (France wins):
- Countdown ran out, "The French Tear Up the Treaty" event fired, France declared war on 1 Nov 1337 (AI).
- Switched to FRA, occupied, war ended within 2 weeks. "The French Reconquest" event showed.
- Checked: step = 3, last = 2, countdown set, not settled, truce set, Calais still English, England still has subjects with a capital in the French region (Aquitaine is cut down to Gascony).

War 3 (England wins):
- England declared on 1 Feb 1338. Switched to ENG, occupied, ended 16 Feb. Checked: step = 4, last = 1, settled, countdown, truce, Calais English.
- I clicked through the pop-ups after this war quickly and did not read the 1429 treaty event text. The variables are correct.

War 4: started on its own (France declared 1338) after the countdown. Its French victory ending was tested earlier in the day from fao_war4.

Subject rules (checked with trigger diagnostics, not by trying the buttons):
- During the active situation every French subject is barred from independence (fao_independence_barred_by_hyw) and none passes fao_independence_war_allowed.
- Subjects of Castile (not involved) are not barred and are allowed.
- fao_independence_strength_margin is negative for French subjects.
- Caveat: the margin test for English subjects used scope:target = FRA, so its result for them is not meaningful. The real scripts set scope:target to the subject's own overlord.
- Not tried in game: the actual independence war button, the independence movement screen.

Cosmetic observations (no fix made):
- War names count phases from the start of the situation across every war between the two countries, so after my accidental no-CB war war 2 was labelled "3rd Phase" and war 3 "6th Phase". In a normal game it should read 1st to 4th.
- Vanilla still says "England has won!" on a French white peace (vanilla text, not set by the mod).

Open design decision (yours): what happens when the non-historical side wins any war. Today it is a white peace plus a 60-month truce (event fao_hyw.6).
