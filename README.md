# EU5 2.0 (EU5 Expanded)

A script mod for Europa Universalis V (built against 1.4.9, version 0.5.0). Scope: an overhaul of
the base game to be more historical and fun, starting with France ([docs/SCOPE.md](docs/SCOPE.md)).
So far it adds a phased Hundred Years' War, an administration map mode for France and England, a
disputed Aquitaine and tighter subject rules. Needs a new campaign. The game loads this folder directly.

## Start here

1. **[STATUS.md](STATUS.md)**: what is being worked on, what is waiting on whom, open bugs and
   untested items.
2. **[CLAUDE.md](CLAUDE.md)**: the working rules (what needs approval, testing, git).
3. Then only the document the task needs, from the table below.

## Documents

| File | What it holds | Read it when |
|---|---|---|
| [STATUS.md](STATUS.md) | Current handoff, open work, questions, bugs, untested items, roadmap | every session |
| [CLAUDE.md](CLAUDE.md) | Working rules and design principles | every session |
| [docs/SCOPE.md](docs/SCOPE.md) | Scope of the mod and the milestone timeline by workstream | planning, or deciding what comes next |
| [docs/CODE_MAP.md](docs/CODE_MAP.md) | Which file does what, saved variables, events, vanilla copies | before touching code |
| [docs/BEHAVIOUR.md](docs/BEHAVIOUR.md) | How the mod behaves in game, system by system | changing or explaining a feature |
| [docs/TESTING.md](docs/TESTING.md) | Verified console commands, logs, text overrides | testing |
| [docs/design/ALLEGIANCE_DESIGN.md](docs/design/ALLEGIANCE_DESIGN.md) | Draft design for defection and forfeiture, not implemented | allegiance work |
| [docs/design/CONTROL_REWORK_0_8.md](docs/design/CONTROL_REWORK_0_8.md) | Draft design for 0.8: control, proximity and cores, world-wide tiers; not implemented | 0.8 and 0.1 work |
| [docs/design/CONTROL_EFFECTS_0_8_D3.md](docs/design/CONTROL_EFFECTS_0_8_D3.md) | Proposal for 0.8 D3: passive integration, conquest floor, anchors, core numbers; numbers are proposals | 0.8 work |
| [docs/design/VANILLA_CONTROL_FINDINGS.md](docs/design/VANILLA_CONTROL_FINDINGS.md) | What vanilla control, proximity, cores and subject types are (read from the game files) | 0.8 and 0.1 work |
| [docs/design/VANILLA_INTEGRATION_FINDINGS.md](docs/design/VANILLA_INTEGRATION_FINDINGS.md) | Vanilla integration speed, proximity modifiers and the 206 `integration_level = core` gates (answers D3 unknowns) | 0.8 work |
| [docs/design/PLAYER_WISHES_INTEGRATION_CONTROL.md](docs/design/PLAYER_WISHES_INTEGRATION_CONTROL.md) | What players on Reddit, Paradox forums and Steam want for integration, control and cores (research, sources, counts) | 0.8 design |
| [docs/design/PLAYER_FEEDBACK_DEEP_RESEARCH.md](docs/design/PLAYER_FEEDBACK_DEEP_RESEARCH.md) | Wider research: forums, Reddit, Steam, wiki, patch notes, Paradox dev diary #134 and mods on proximity, cores, integration and control | 0.8 design |
| [docs/design/PLAYER_REACTION_1_5_INTEGRATION.md](docs/design/PLAYER_REACTION_1_5_INTEGRATION.md) | Community reaction to Paradox's 1.5 integration and coring plan (Tinto Talks #134): forum thread, Reddit, Paradox's silence, alternatives, what it changes in the earlier conclusion | 0.8 design |
| [docs/design/COMMUNITY_POSTS_INTEGRATION_AND_CORING.md](docs/design/COMMUNITY_POSTS_INTEGRATION_AND_CORING.md) | Summary of two player posts on integration and coring (a Reddit critique of Tinto Talks #134 and the translated Zhihu essay) and how they fit D3 and D4 | 0.8 design |
| [docs/design/PATH_TO_1836.md](docs/design/PATH_TO_1836.md) | Proposed plan for reaching the 1836 map, not approved | 1836-goal work |
| [docs/baseline/README.md](docs/baseline/README.md) | Vanilla observer run (1337 to 1836) and how it differs from the 1836 target map | 1836-goal work |
| [docs/history/DEVELOPMENT_ARCHIVE.md](docs/history/DEVELOPMENT_ARCHIVE.md) | Old notes and test results, oldest first | search it, never read it whole |

## Folders

| Folder | Contents |
|---|---|
| `in_game/` | Script, events and the map mode (see the code map) |
| `main_menu/` | Localization, modifiers, colours, icons |
| `.metadata/` | Mod name, version and supported game version |
| `docs/` | Documentation; the game does not load it |
| `.claude/` | `developer` and `reviewer` agent definitions |

Script names use the `fao_` prefix. The mod's display name is EU5 2.0; its id (`french_overhaul`), folder name and
`fao_` prefix are unchanged on purpose, because changing them could break saves.

## Keeping this current

- What is being worked on changes: update `STATUS.md`.
- The mod behaves differently: update `docs/BEHAVIOUR.md`.
- A file, variable, event or vanilla copy is added or removed: update `docs/CODE_MAP.md`.
- A fact belongs in one of these files only. Link to it from the others.
