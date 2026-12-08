# Development log
Older history is in DEVELOPMENT_ARCHIVE.md. Open problems are in NOTES.md.

## Current handoff (7 Dec 2026)
**Branch:** `task/french-war1-treaty`, not merged.

**State**
- War 1 French treaty and England revenge chain: built, reviewed, tested in game.
- Partner cost (4 months of income) and English-held Flanders: built, reviewer approved,
  NOT tested in game.
- Allegiance and defection design document: being drafted; no gameplay script until the user
  approves the design. Do not simply block "Betray our Allegiance".
- Workflow made leaner (CLAUDE.md, TESTING.md, agents).

**Next steps**
1. Test four England cases: 335 gold; enough gold; Flanders an English subject; Flanders
   independent and eligible. Then ask the user about merging.
2. User approval needed for the new saved variable `fao_hyw_pact_held`.
3. User reviews the allegiance design.
4. Later: release copy without `.claude/`, `CLAUDE.md`, `TESTING.md`, `DEVELOPMENT_*.md`, `.git/`.
   No upload until the user has reviewed it.

**Roadmap (user):** 0.1 relationship tiers, 0.2 revenue and taxation, 0.3 appanages and fiefs,
0.4 centralization and resistance, 0.5 English claims and Aquitaine, 0.6 war events and treaties,
0.7 Burgundy, Armagnacs and civil war, 1.0 complete.

## Test results, 7 Dec 2026 (`task/french-war1-treaty`)
Passed in game, no mod entries in error.log:
- War 1 French treaty: Aquitaine and Ponthieu to France, Jersey stays English, English cores in
  France gone, homage modifier, England-Scotland truce, 240-month countdown, situation active.
- Brittany revenge chain: 24-month event, French payment, 12-month roll, Brittany leaves France,
  allies England and joins the war.
- Revenge war: French win is total victory; English win returns land and cores, removes homage,
  applies the 1360 treaty and moves to war 2.
- War 3 pop-up and its land and subject changes.
- Contested stripes appear once the treaty is torn up (faint, base looks more English than French).
- A French subject's independence movement action is greyed out (vanilla rules may contribute).
- Console shortcuts used: countdown set by hand, gold added, `occupy_war_enemies`. Saves were
  copied to `save games backup 2026-12-07`.

Earlier passes (on `main`): Aquitaine setup; loyalty penalty; daily war score check; wars 1-3
resolve and advance; war 4 French victory; Unconditional Surrender blocked (intended); war names;
map mode colours (before the five-layer rewrite).
