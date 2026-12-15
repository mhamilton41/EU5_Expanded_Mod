# Status

Start here. How the mod behaves is in [docs/BEHAVIOUR.md](docs/BEHAVIOUR.md), where the code lives
in [docs/CODE_MAP.md](docs/CODE_MAP.md), older history in
[docs/history/DEVELOPMENT_ARCHIVE.md](docs/history/DEVELOPMENT_ARCHIVE.md).

## Current handoff (13 Dec 2026)

**Where the work is.** The newest state is branch `claude/project-thread-7l07dr` (13 Dec). It
contains all the `task/*` branches, including `task/hyw-cleanup`, `task/french-war1-treaty`,
`task/war-names` and `task/join-github-main`. When this was written it was not on GitHub and
`main` there (`mhamilton41/EU5_Expanded_Mod`) was still the older import, with pull request 1
open. Run `git fetch` and check `git log` and the branch before relying on this.

The mod folder is switched to `main` and pulled by Claude after every merge (game closed, clean tree),
never by the owner. Check `git branch` and `git log` there before relying on this.

**Last gameplay work** (8 Dec): HYW cleanup, commit af0b2ab. Added saved variable `fao_hyw_taken`
(user-approved); removed `fao_hyw_stall_fallback` after the reviewer rejected it.

**Built, reviewed and tested in game:** the war 1 French treaty and England's revenge chain; the partner
cost and the English-held Flanders options.

**Last documentation work** (13 Dec): docs reorganised into `README.md`, `STATUS.md` and `docs/`.
No script changed.

## In-game test run, 15 Dec 2026 (game 1.4.10, mod folder on `main` at 49f0215)

Run by Claude on the owner's PC, new 1337 campaign, then France, England and Brittany. All logs read
(`error.log` rotated into `error.1` to `error.3`, `game.log`, `debug.log`).

| Feature | Result | What was seen |
|---|---|---|
| Startup, all new files | **Pass** | No parse or key errors from the mod. One warning (`fao_end_truce_action` in no AI list), now fixed by `fao_allegiance_list.txt` and confirmed gone |
| `fao_allegiance.1` / `.2` text and options | **Pass** | Plain, truce and treaty text all show with names; three options on `.2` |
| `.1` "Receive them" | **Pass** | Brittany became England's vassal, 10-year cooldown on the defect action, old liege got `fao_truce_right` |
| AI defection through the real action | **Pass** | Artois defected to England from the monthly AI run; the chain ran with the right names |
| 24-month truce right | **Pass** | After a white peace, "End the Truce" showed with text, asked to confirm, removed the truce and the modifier. Truce-break penalty not measured |
| Hidden labels | **Pass** | `.4` for the subject, `.6` for the lord with a spy network of 60. `add_spy_network` and `spy_network` syntax are valid. `.3`, `.5`, `.7` not seen |
| 1360 gap fix | **Pass** | `fao_switch_to_england` left an independent country alone and moved a French subject (Armagnac) to England |
| Trust penalty | **Partly tested** | Protest ran with no error, the modifier file and effect match vanilla usage. The entry was not seen in the diplomacy view (icon-only list) |

Not tested in this run: the strength rule for independence wars (step 5), a war that starts early after "end the
truce" (step 6), `.3`, `.5`, `.7`, the AI using "End the Truce", the opinion modifier in the UI. All of these passed in the retest below.

Findings: (1) While `fao_allegiance.1` or `.2` is open as a notification for a country that is not its
target, the game redraws it every frame and logs hundreds of `fao_liege` / `fao_patron` errors a second
(2,000+ in 15 s). Log noise only; not fixed (the tooltips have no scopes). (2) Vanilla `add_casus_belli`
errors from `on_action/_hardcoded.txt:1126` and `independence_movement.txt:177` appear after
`add_liberty_desire = 100`; vanilla, not the mod. (3) The vanilla action called "Betray our Allegiance"
is not the mod's defection; the chain starts from "Attempt Defection" (`hyw_defect_action`).

## In-game retest, 15 Dec 2026 (game 1.4.10, mod folder on `main` at a00d294)

Run by Claude on the owner's PC; results passed on by the coordinator.

| Feature | Result | What was seen |
|---|---|---|
| 125% strength rule (independence wars) | **Pass** | |
| War starting early after "End the Truce" | **Pass** | |
| AI uses "End the Truce" | **Pass** | The French AI uses it. The English AI never does, because it is under half of France's strength (`ai_will_do`) |
| Hidden labels `.3`, `.4`, `.5`, `.7` | **Pass** | |
| Trust entry "Took Our Vassal" | **Pass** | -19.66 |
| AI-list warning for `fao_end_truce_action` | **Pass** | Gone |
| "End the Truce" removes the truce | **Fail, fixed below, then Pass on retest (15 Dec)** | It removed the truce on the actor's side only. After France used it England still had a truce with France, and the reverse |

Console-only error: `add_casus_belli` target error at `fao_allegiance_events.txt:180` when the event
option is fired from the console without scopes. Not reachable in normal play.

**Fix (15 Dec), retest passed in game the same day.** New `fao_remove_truce_both_sides` in
`fao_allegiance_effects.txt` (neutral file) removes the truce from both countries. Used by
`fao_end_truce_action` and by option `.2.c`, which had the same one-sided call. The pass was reported to
this thread through the coordinator; the check details are not recorded here. Still unknown: whether the
leftover one-sided truce blocked a real war declaration; the early war test passed, so it may not.

## Allegiance Slice 1 (14 Dec 2026): built, tested in game 15 Dec (table above)

Merged to `main` as pull request 9 (14 Dec). The owner merged it; approval of the new saved variable
`fao_treaty_allegiance` was not stated in words. Not tested in game yet. What it does is in
[BEHAVIOUR.md](docs/BEHAVIOUR.md); the decisions behind it are section 12 of the design.

**Test steps** (Claude runs these in game; new 1337 campaign, game closed while the files are
copied; check every log in the logs folder afterwards, not only `error.log`):
1. Start the game and check the logs for errors naming `fao_allegiance`, `fao_opinion_took_our_vassal`
   or `fao_independence_strength_margin`. Syntax mistakes would show here first.
2. Play France or England. Make a subject disloyal: `effect c:BRI = { add_liberty_desire = 100 }`
   (adjust the tag), settle the Robert d'Artois event so the situation is active, then use "Betray our
   Allegiance" as that subject (or play England and wait for the AI). Expect `fao_allegiance.1` for the
   other crown.
3. Accept: the subject becomes a vassal of the other crown and `fao_allegiance.2` opens for the old
   liege. Check each of the three options: prestige loss only; opinion penalty only; truce ended plus a
   subjugation casus belli on the subject.
4. Repeat inside a truce, after war 1 ends: `fao_allegiance.1` and `.2` should use the truce text. For
   the treaty text, check the variable first: `effect c:AMG = { if = { limit = { has_variable =
   fao_treaty_allegiance } add_gold = 1 } }` after the 1360 treaty.
5. Strength rule: a subject outside the war (try Granada under Castile) should be unable to declare
   an independence war unless 25% stronger; a direct subject of England or France cannot at all
   while the situation is active; an ally's subject can.
6. Watch for a war that starts early after "end the truce": the scripted next war should still start
   when the countdown ends.
7. **24-month truce right** (built 15 Dec): after step 3 with "We cannot stop them" or "Protest" for the
   old liege, check that it has the modifier "Right to End the Truce" (tooltip shows the time left) and,
   in the Hundred Years' War situation, the action "End the Truce". Use it: the truce with the other
   crown should go with no truce-break penalty (no opinion or prestige hit from `on_truce_broken`), and
   the modifier should go too. Then check: the action is not offered once the modifier ends (advance
   24 months, or `effect c:FRA = { remove_country_modifier = fao_truce_right }`), nor when no truce
   exists; option "End the truce... and make them pay" also removes the modifier; the AI crown uses it
   when strong. Check every log for errors naming `fao_end_truce_action` or `fao_truce_right`. If the
   action shows blank text, the localization keys `fao_end_truce_action` and `_desc` are the first
   suspects; the generic action syntax is copied from `hyw_defect_action` but nothing was run.

**Trust penalty (15 Dec 2026): built, not tested in game.** Protesting in `fao_allegiance.2` now also
adds trust modifier `fao_trust_took_our_vassal` (-20, fades 2 a year) for the old liege toward the crown
that took its vassal (new file `in_game/common/biases/fao_trust.txt`). Extra test steps:
9. Start the game and check all logs for errors naming `fao_trust_took_our_vassal` or
   `add_trust_equilibrium`.
10. After step 3, choose "Protest" as the old liege. Open the diplomatic view of the old liege and the
   other crown: opinion should show "Took Our Vassal" and trust should show the same entry, about 20
   lower than before. Check the other options (let them go, end the truce) add no trust entry.
   Whether the penalty sits on the liege's trust in the patron, or the reverse, is not confirmed
   from the game files; if it is reversed, swap to `reverse_add_trust_equilibrium`.

**Known limits.** No hidden-number labels, no secret-talks stage. The 24-month truce right and the trust
penalty were added 15 Dec, untested; the truce right ends the truce only, with no casus belli on the defector. The war 1 French win treaty does not set `fao_treaty_allegiance`.
The 160% replacement (patron strength, expiring flag) is not built; `fao_hyw_veteran` is now unused.

## 0.8 step 1: world-wide Administration map mode (15 Dec 2026): built, not tested in game

Display only. The map mode's colours and tooltip tier tests now use live scripted triggers
(`in_game/common/scripted_triggers/fao_layer_triggers.txt`), so every country is shown, not only France and
England. No gameplay change, no new saved variable, the stored `fao_tier` is untouched (still feeds the
French -10% modifier, which waits for the control step). New legend, mode description and tooltip text.
Reviewed by the reviewer agent (approved, no blocking findings). Rule table: [BEHAVIOUR.md](docs/BEHAVIOUR.md). Not built: scaling the 1 vs 2 distance to realm size, a general
"across the sea" rule, highlighting one realm on selection.

**Test steps** (Claude or a device thread runs these; read every log, not only `error.log`):
1. Start the game, read the logs for errors naming `fao_layer_`, `fao_subject_level_3`, `fao_direct_level_3_subject`,
   `familial_governor`, `pronoia` or `secessionists` (an unknown subject type key shows here), or the map mode.
2. Open the map mode picker, choose "Administration". Expect the legend to list five layers with the new text
   and "Outside the layers"; hover the mode to read the description.
3. Look outside France and England (Castile, the Ottomans, Poland): independent land near the capital blue,
   far land light blue, subjects gold or teal, nothing grey except unowned land and tributaries.
4. Hover a French location, an English location and a foreign one; each tooltip must name its layer, and a
   foreign one the generic reason text ("The owner's own land, ..."). A raw `[ROOT...` or key name in the
   text is a failure.
5. Make a country conquer a province (or `effect` a vassal into an appanage or fiefdom): the colour must
   change at once, without waiting a month or a year.
6. If the map mode errors at load because a scripted trigger is not accepted in a map mode, the fallback is to
   inline the trigger bodies in `map_modes.txt` (report it, do not guess).

## Allegiance hidden labels (15 Dec 2026): built, not tested in game

Pull stays hidden; a yearly event tells a player subject its label (loyal, wavering, ready to leave), and
a player lord the label of a subject that is not loyal, but only with a spy network of 50 or more in
that subject. No new saved variable. What it does is in [BEHAVIOUR.md](docs/BEHAVIOUR.md).

**Test steps** (Claude runs these in game; needs the Slice 1 steps to have passed; check every log, not only `error.log`):
1. Start the game and read the logs for errors naming `fao_allegiance_labels`,
   `fao_yearly_allegiance_labels` or `spy_network`. A wrong `spy_network` or `is_ai` syntax shows first.
2. Play a French subject with its capital in France (Brittany or Burgundy). Wait for the next
   yearly pulse (once a year, on a day the game picks). Expect `fao_allegiance.3` (loyal).
3. Raise the discontent: `effect c:BRI = { add_liberty_desire = 100 }` plus bad opinion of France
   (`add_opinion` with France as target), or play England so the claim and strength parts rise. The next
   yearly pulse should show `.4`, then `.5` at 60 or more.
4. Play France or England. With no spy network in the subject, nothing should arrive. Build one
   to 50 or more (`effect c:FRA = { add_spy_network = { target = c:BRI value = 60 } }`; the effect name is
   from the wiki and untested), make the subject disloyal as in step 3, and expect `.6` or `.7` at the
   next pulse. A loyal subject should send nothing.
5. An AI-only pair (neither side a player) should show no events.

## Next steps

The owner accepted the four cleanup paths and the saved variables `fao_hyw_pact_held` and
`fao_hyw_taken` on 13 Dec (in-game results below).

1. **Owner and lead:** work through [the allegiance design](docs/design/ALLEGIANCE_DESIGN.md), one
   question at a time, no agents: legitimate defection, how a liege can prevent it, what happens
   after it, how treaties affect it. Implement only what is approved. Do not simply block "Betray
   our Allegiance".
2. Redesign the missing countdown (first open bug) and test it separately.
3. Later: a release copy without `.claude/`, `CLAUDE.md`, `STATUS.md`, `docs/` and `.git/`. No
   upload until the owner has reviewed it.

### Cleanup paths: in-game results (13 Dec, game 1.4.10)

All passed in the alternate branch (France wins war 1), from a new 1337 campaign, with the script
of `main` at `6fb34bb`. Effects were run from the console on a paused game, so the monthly and daily
hooks and England's choice event `fao_hyw.8` were not exercised.

| Path | Result | What was checked |
|---|---|---|
| England wins the revenge war | **Pass** | Foix (taken, still a French subject) became an English vassal; Auvergne (taken, released first) stayed independent; `fao_hyw_taken` and `fao_hyw_alt` cleared, step 2 |
| France wins the revenge war | **Pass** | Brittany, allied to England and in the war, was no longer England's ally afterwards and stayed independent; `fao_hyw_partner` cleared, war over |
| France pays, England holds Flanders at the roll | **Pass** | Refund `+128.90`; treasury 1.13K before paying and after the refund; `fao_hyw_bribed` removed, `fao_hyw_pact_held` set |
| England takes Flanders after choosing it | **Pass** | `fao_hyw.9` showed the held-Flanders text with only "Idle rumours" (the normal text and pay option showed while Flanders was French) |

Both wins went through a declared war, `occupy_war_enemies` and `fao_hyw_check_war_score`, and the
war 1 homage event (`fao_hyw.7`) appeared this time. Flanders as the partner whose alliance breaks
was not tested.

Logs (all logs written during the run were checked): no mod errors. `error.log` holds startup noise
and two `Invalid size of trigger container input evaluation weights` lines, both logged while
compiling a console test command. Elsewhere, the mod appears only in loader lines, including the
expected duplicate key `HUNDRED_YEARS_WAR_NAME`.

## Waiting on the owner

- Approval of the new saved variable `fao_treaty_allegiance`. The Slice 1 in-game test is Claude's to
  run (request game access), not the owner's.
- Decided (14 Dec): the five decisions in section 12 of the allegiance design (answers recorded there).
- Decided (14 Dec): allegiance "Slice 1" counts under roadmap 0.6.
- Dominions: the owner's tentative view (15 Dec) is administration layer 4, not 3, because they are
  more autonomous than vassals (Dominion of Canada). Not final and not built; the script still uses layer 3.
- Decided (14 Dec): the old "local only" Git rule may change. `CLAUDE.md` already carries the push
  and merge policy, so nothing more is needed unless the owner wants it adjusted.

## Open bugs and gaps

- **No countdown after an unscripted end** (found 8 Dec): a Hundred Years' War war that ends without
  a scripted result schedules no next war. In the alternate branch its variables also stay.
- War 1 treaty pop-up (`fao_hyw.7`) did not appear when the war ended (one run, 7 Dec; it did appear
  on 13 Dec). It displays from the console.
- England is not Scotland's overlord at the start and the Balliol civil war carries on, so the
  treaty's Scotland clause has little visible effect.
- Vassals can defect during a truce (vanilla `hyw_defect_action`). Allegiance Slice 1 gives the old
  liege an answer (built, not tested in game). The defection itself is still not blocked.
- Likely cause of Flanders turning English (from game files and a "Brewer of Gent" notification, not
  observed): vanilla `hundred_years_war.220` raises liberty desire, the disloyal vassal uses
  `hyw_defect_action`, and `hundred_years_war.230` makes it an English vassal.
- `fao_hyw.6` (white peace for a win against history) looks unreachable since the war 1 treaty was
  added: every such win is now either that treaty or the same side winning twice. Code inspection
  only (13 Dec).
- Fixed 15 Dec, tested in game 15 Dec (passed, see the test table): the 1360 treaty moved AMG, IJO, AST, COM, PER, VNT and ANG to
  England even if they had left France. `fao_switch_to_england` (also used by the 1429 treaty) now
  moves only a country that is still a French subject. Test: let England win war 1 (alternate or
  normal branch) with one of the seven independent or a subject of another country, and another
  still a French subject. After the 1360 treaty the first must stay where it was and the second must
  be an English vassal.

### Review findings on the revenge chain, not fixed

The free Flanders option gives up the chance of Brittany, and the AI picks it about half the time.
English-held Brittany, or Flanders in union (not subject) with England, is not offered.

1. A partner England has allied itself before the roll is reported as refusing.
2. A player-controlled partner gets no choice.
3. If England chooses late, France's payment can come after the roll and do nothing.
4. (Changed by af0b2ab.)
5. After an English revenge win Aquitaine does not exist (possible error.log noise in war 2).
6. Aquitaine land outside France and Flanders is not returned.
7. The Scotland white peace only covers a war where England and Scotland are the leaders.
8. Vanilla `flavor_eng.2` (1400+) could end the situation if England also loses Jersey.

Finding 5 was partly confirmed in game (which part is not recorded); the others are not tested.

## Not yet tested in game

- Cleanup paths: Flanders as the partner whose alliance breaks; the same paths reached by monthly
  play instead of console effects.
- English-held Flanders freed before the revenge war (should stay out); Flanders turning English
  after England or France paid; AI choice between the partner options.
- Revenge chain: Flanders as partner, a failed roll, a player England declaring by itself.
- Contested-country stripes after wars 1, 2 and 4, and Terrain map mode stripes.
- The 125% strength rule for every subject (independence wars and resisting annexation).
- Five-layer administration rules, and the world-wide live layers (0.8 step 1, steps in its section above).
- English total victory.

Passed tests are in the archive under "Test results".

## Goal and roadmap

Scope (an overhaul of the base game to be more historical and fun) and the milestone timeline by
workstream are in [docs/SCOPE.md](docs/SCOPE.md).

**Long-range goal:** a campaign starting 1 Jan 1337 should reach the owner's 1836 target map by
1 Jan 1836. The overview files for it (`baseline_summary_1836.md`, `baseline_vs_target_1836.md`,
`baseline_run_notes.md`) are in [docs/baseline/](docs/baseline/README.md); `target_map_1836.png` is
not in the repo or the project files. The observer runs in Step 0 are vanilla (no mods) and do not
wait for the allegiance work (owner, 15 Dec). The proposed plan is
[docs/design/PATH_TO_1836.md](docs/design/PATH_TO_1836.md); it starts after the cleanup retests and
the allegiance work (owner, 13 Dec). Step 0 started 15 Dec; its work sheet is in that file.

**Roadmap (owner, updated 15 Dec):** 0.1 relationship tiers, 0.2 revenue and taxation, 0.3 appanages and
fiefs, 0.4 centralization and resistance, 0.5 English claims and Aquitaine, 0.6 war events and treaties,
0.7 Burgundy, Armagnacs and civil war, **0.8 control, proximity and cores rework (the whole world follows
the relationship tier list, obvious to the player; 0.1 may be revisited after it)**, **0.9 allegiance
follow-through (placeholder number)**, 1.0 complete (0.1 to 0.9 built and tested, plus a clean release copy
without dev files), **1.1 to 1.5 the 1836 plan step by step (observer runs, China and Russia, colonisation
and Britain, revolutions and the 19th century, fallback events for the great powers)**, **2.1 to 2.3 fun
content (all to define)**. Dominions stay in layer 3 for now. State per version is in
[docs/SCOPE.md](docs/SCOPE.md) section C.
