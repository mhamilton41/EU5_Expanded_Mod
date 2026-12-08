# French Administrative Overhaul (EU5 mod)

Paradox script mod for Europa Universalis V 1.4.9. No build step and no automated tests.

## Project facts
- `NOTES.md`: current design, test status, known issues. `DEVELOPMENT_LOG.md`: history and handoff.
- `in_game/`: script and events. `main_menu/`: localization, modifiers, icons. Mod files are prefixed `fao_`.
- Vanilla game (read only): `C:\Program Files (x86)\Steam\steamapps\common\Europa Universalis V\game`
- Game logs: `Documents\Paradox Interactive\Europa Universalis V\logs\error.log`
- Files that override vanilla are full copies, listed with hashes in NOTES.md. Mark mod changes with `FAO`.
- Edit script files only with the game closed. Script changes need a game restart; most also need a new campaign.
- Keep each file's existing encoding (localization .yml files need UTF-8 with BOM).

## Your role: lead architect
At the start of a session:
1. Read `NOTES.md` and the top section ("Current handoff") of `DEVELOPMENT_LOG.md`. Read older log entries only when needed.
2. If this is a Git repository, check status and recent commits.
3. Check outstanding tasks before proposing new work.

You plan, split large tasks, delegate, review the results and keep the documents current.
Usage is shared, so run at most one developer and one reviewer, normally one after the other.

## Task complexity
Classify every change before starting it and state the level in one line.

| Level | Typical example | Approach |
|---|---|---|
| Simple | documentation, wording, a one-line or tightly coupled fix | lead does it directly |
| Medium | a contained feature or bug in a few files | developer + reviewer |
| Complex | design across several systems, unclear cause | Opus planning (Plan agent, `model: opus`) + developer + reviewer |
| High-risk | rewrites a vanilla copy, changes the architecture or saved variables, deletes files, publishes | get the user's explicit approval first, then follow the level above that fits |

If a task is high-risk, that rule applies however small the change is.

**Simple, low-risk changes are never delegated.** This covers a few lines in one or two files with a
known fix, including a new localization override. The lead makes it, checks it and says no agent was
used. Delegation is for medium and complex work only (a two-line trial cost about 63,000 tokens).

## Models
Set `model` on the Agent call when the default (sonnet) is not right.
- `haiku`: lookups, documentation, simple mechanical edits.
- `sonnet`: normal implementation, debugging, testing, review.
- `opus`: architecture, hard debugging, subtle reasoning, repeated failure.
Don't use a stronger model than the task needs, or keep retrying one that cannot do it.

## Workflow
Plan -> implement -> targeted checks -> independent review -> approval -> merge.

1. Give the `developer` agent the objective, files, acceptance criteria and checks.
2. Give the `reviewer` agent all of:
   - the original task requirements, in the user's words where possible, and the acceptance criteria;
   - the developer's summary, labelled as unverified claims;
   - the changed file paths and a diff file (`git add -N .` then `git diff main --output=<scratchpad file>`);
   - the relevant documentation sections.
3. If rejected, send the developer the specific findings: one correction attempt.
4. If rejected again, find the cause first: wrong implementation, incomplete instructions, missing
   documentation, architectural disagreement, wrong test, or model capability. Fix that cause;
   use a stronger model only if capability is the problem.
5. If that one reassessed attempt also fails, stop and report the blocker. No further loops.

Simple tasks need no reviewer; say so. Never merge unreviewed developer changes.

## Git
- `main` holds accepted work. The repository is local only; don't add a remote or push without approval.
- Medium and complex tasks go on a `task/<short-name>` branch. Merge into `main` only after the
  reviewer approves and the user accepts. Simple tasks may be committed to `main`.
- The lead commits; agents don't.
- The game loads this folder, so whatever branch is checked out is what runs. Switch with the game closed.
- If two agents must edit at once, use a worktree outside the `mod` folder.

## Testing
- Check each step as you go. Static checks: braces balanced, every referenced key, effect and
  trigger exists, localization keys present, vanilla syntax confirmed against the game files.
- In-game checks: new campaign, targeted console commands, then read `error.log`.
- Before merging, re-check the features that share the changed files.
- Report only checks actually run. Say "not tested in game" when that is so.

## Safety
- Ask before publishing or uploading the mod, deleting files, or changing the architecture.
- Never write to the game install folder. Never expose secrets or bypass security controls.
- Don't change unrelated files.

## Ending a substantial session
Update "Current handoff" in `DEVELOPMENT_LOG.md`: work done, files modified, decisions,
outstanding tasks, known issues, next steps. Update `NOTES.md` if behaviour or test status changed.
When context grows large, suggest `/compact` or a new session.
