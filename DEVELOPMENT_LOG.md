# Development log
Older history is in DEVELOPMENT_ARCHIVE.md. Open problems are in NOTES.md.

## Current handoff (8 Dec 2026)
**Branch:** `task/hyw-cleanup` (on top of `task/french-war1-treaty`), not merged.

**State**
- HYW cleanup (af0b2ab): saved variable `fao_hyw_taken` (user-approved, see NOTES.md);
  `fao_hyw_stall_fallback` removed after reviewer rejection. Open gap: a HYW war ending without a
  scripted result leaves no countdown; redesign and test separately.
- Four cleanup paths checked by code inspection on 8 Dec; in-game re-test still to do.
- GitHub `main` (4ec9909) and the local work had unrelated histories. `task/join-github-main`
  joins them (README.md kept, no mod file changed) so a pull request into `main` is possible.
  Neither `main` changed; user decides on merging (merge commit, not squash).
- War 1 French treaty and England revenge chain: built, reviewed, tested in game.
- Partner cost (4 months of income) and English-held Flanders: built, reviewed, the four England
  cases passed in game.
- Allegiance and defection design: ALLEGIANCE_DESIGN.md, awaiting the user. No gameplay script
  until approved. Do not simply block "Betray our Allegiance".
- Workflow made leaner (CLAUDE.md, TESTING.md, agents).

**Next steps**
1. User re-tests the four cleanup paths, then decides on merging, including the saved variables
   `fao_hyw_pact_held` and `fao_hyw_taken`, and on what to do about the two `main`s.
2. Work through ALLEGIANCE_DESIGN.md with the user, one question per step, no agents: legitimate
   defection; how a liege can prevent it; what happens after it; how treaties affect it; then
   implement what is approved.
3. Later: release copy without `.claude/`, `CLAUDE.md`, `TESTING.md`, `DEVELOPMENT_*.md`, `ALLEGIANCE_DESIGN.md`, `.git/`.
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

Partner options (commit 08269f1), from the post-treaty 1338 save with console setup:
- Flanders an English vassal: free option only (no paid Flanders option), held-Flanders text, no
  French payment event, still a vassal and no alliance added, in the revenge war.
- Flanders independent, England at 335 gold: paid option shown, cost 148 (4 months), gold fell to
  187. This covers both "335 gold" and "enough gold".

Earlier passes (on `main`): Aquitaine setup; loyalty penalty; daily war score check; wars 1-3
resolve and advance; war 4 French victory; Unconditional Surrender blocked (intended); war names;
map mode colours (before the five-layer rewrite).
