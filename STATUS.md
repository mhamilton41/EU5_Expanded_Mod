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

To bring it into the mod folder, with the game closed and no uncommitted work:
`git merge claude/project-thread-7l07dr` (a fast-forward from `task/hyw-cleanup`).

**Last gameplay work** (8 Dec): HYW cleanup, commit af0b2ab. Added saved variable `fao_hyw_taken`
(user-approved); removed `fao_hyw_stall_fallback` after the reviewer rejected it.

**Built, reviewed and tested in game:** the war 1 French treaty and England's revenge chain; the partner
cost and the English-held Flanders options.

**Last documentation work** (13 Dec): docs reorganised into `README.md`, `STATUS.md` and `docs/`.
No script changed.

## Next steps

1. **Owner:** re-test the four cleanup paths below, then accept or reject them and the saved
   variables `fao_hyw_pact_held` and `fao_hyw_taken`.
2. **Owner and lead:** work through [the allegiance design](docs/design/ALLEGIANCE_DESIGN.md), one
   question at a time, no agents: legitimate defection, how a liege can prevent it, what happens
   after it, how treaties affect it. Implement only what is approved. Do not simply block "Betray
   our Allegiance".
3. Redesign the missing countdown (first open bug) and test it separately.
4. Later: a release copy without `.claude/`, `CLAUDE.md`, `STATUS.md`, `docs/` and `.git/`. No
   upload until the owner has reviewed it.

### The four paths to re-test (code inspection only, not tested in game)

All are in the alternate branch (France wins war 1). Console commands: [docs/TESTING.md](docs/TESTING.md).

1. England wins the revenge war: subjects marked `fao_hyw_taken` that are still French subjects
   become English vassals.
2. France wins the revenge war: England's alliance with its chosen partner breaks.
3. France pays to keep Flanders, England holds Flanders at the roll: France is refunded.
4. England takes Flanders after choosing it: France's event `fao_hyw.9` shows the held-Flanders text.

## Waiting on the owner

- The five decisions in section 12 of the allegiance design.
- Whether allegiance "Slice 1" counts under roadmap 0.1 or 0.6.
- Whether dominions belong in administration layer 3.
- The Git rule in `CLAUDE.md` says "local only; no remote or push without approval", but the repo
  now has a GitHub remote. Should the rule change?

## Open bugs and gaps

- **No countdown after an unscripted end** (found 8 Dec): a Hundred Years' War war that ends without
  a scripted result schedules no next war. In the alternate branch its variables also stay.
- War 1 treaty pop-up (`fao_hyw.7`) did not appear when the war ended (one run, 7 Dec). It displays
  from the console.
- England is not Scotland's overlord at the start and the Balliol civil war carries on, so the
  treaty's Scotland clause has little visible effect.
- Vassals can defect during a truce (vanilla `hyw_defect_action`). To be handled by the allegiance
  design, not blocked outright.
- Likely cause of Flanders turning English (from game files and a "Brewer of Gent" notification, not
  observed): vanilla `hundred_years_war.220` raises liberty desire, the disloyal vassal uses
  `hyw_defect_action`, and `hundred_years_war.230` makes it an English vassal.
- `fao_hyw.6` (white peace for a win against history) looks unreachable since the war 1 treaty was
  added: every such win is now either that treaty or the same side winning twice. Code inspection
  only (13 Dec).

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

- The four cleanup paths above.
- English-held Flanders freed before the revenge war (should stay out); Flanders turning English
  after England or France paid; AI choice between the partner options.
- Revenge chain: Flanders as partner, a failed roll, a player England declaring by itself.
- Contested-country stripes after wars 1, 2 and 4, and Terrain map mode stripes.
- The 160% strength rule for English subjects.
- Five-layer administration rules.
- English total victory.

Passed tests are in the archive under "Test results".

## Goal and roadmap

**Long-range goal:** a campaign starting 1 Jan 1337 should reach the owner's 1836 target map by
1 Jan 1836. The overview files for it (`baseline_summary_1836.md`, `baseline_vs_target_1836.md`,
`baseline_run_notes.md`, `target_map_1836.png`) are not in this repo. The proposed plan is
[docs/design/PATH_TO_1836.md](docs/design/PATH_TO_1836.md); it starts after the cleanup retests and
the allegiance work (owner, 13 Dec).

**Roadmap (owner):** 0.1 relationship tiers, 0.2 revenue and taxation, 0.3 appanages and fiefs,
0.4 centralization and resistance, 0.5 English claims and Aquitaine, 0.6 war events and treaties,
0.7 Burgundy, Armagnacs and civil war, 1.0 complete.
