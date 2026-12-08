# French Administrative Overhaul (EU5 mod)

Paradox script mod for Europa Universalis V 1.4.9. No build step, no automated tests.

## Where things are
- `NOTES.md`: current behaviour, open bugs, review findings, untested items.
- `DEVELOPMENT_LOG.md`: handoff, decisions, test results. Older history: `DEVELOPMENT_ARCHIVE.md`
  (search it; never read it whole).
- `TESTING.md`: console commands, logs, text overrides. Read only when testing.
- `in_game/`: script and events. `main_menu/`: localization, modifiers, icons. Prefix `fao_`.
- Vanilla game (read only): `C:\Program Files (x86)\Steam\steamapps\common\Europa Universalis V\game`

## Rules
- Files that override vanilla are full copies, listed with hashes in NOTES.md. Mark changes `FAO`.
- Edit script files only with the game closed. Script changes need a restart, most a new campaign.
- Keep each file's encoding (localization .yml needs UTF-8 with BOM).
- Ask first: publishing or uploading, deleting files or established mechanics, major design or
  architecture changes, new or changed saved variables, rewriting a vanilla copy, anything
  irreversible. This applies however small the change is. The one exception is a `task/*` push that
  meets the push and merge policy under Git.
- Never write to the game folder, expose secrets, bypass security controls, or add third-party
  tools or services. Don't change unrelated files.

## Design principles
Make the Hundred Years' War feel like the Hundred Years' War, not a scripted sequence the player
watches. Historically grounded, not historically inevitable; small countries have agency; losing is
not the end. Every feature must pass: Did something like this happen? Does the mechanic represent
the reason? Is it an interesting decision? Can the AI use it? Are plausible alternate outcomes
possible? Prefer the simplest mechanic that does this, using the game's existing systems.
Never trade accuracy or testing for token savings.

## Who does the work
State the level in one line.

| Level | Examples | Approach |
|---|---|---|
| Simple | text, lookups, documentation, few-line fix | lead; never delegated |
| Medium | contained feature or bug in a few files | lead, unless delegation clearly helps |
| Complex | new system, long event chain, unclear cause | developer + reviewer |

- Design is a discussion between the user and the lead, one scoped question at a time with a short
  answer, kept separate from implementation. No agents for design. Use Opus only when the user
  agrees a question is hard enough.
- Settle the historical principles with the user before proposing implementation details.
- Usage budgets are real limits. If a task expands beyond its scope (a simple question heading into
  tens of thousands of tokens), stop, explain why and ask to narrow it.

- A reviewer is required for developer work, and for any change to war, truce, territory or subject
  effects, saved variables or vanilla copies. Never merge unreviewed developer changes.
- At most one developer and one reviewer. Models: `haiku` lookups and mechanical edits, `sonnet`
  (default) implementation and review, `opus` hard debugging.
- Brief an agent with only the task, acceptance criteria, relevant paths and checks. Give the
  reviewer the requirements (user's words), the developer's summary and a diff file of the changes
  not yet reviewed.
- Rejected: one correction. Rejected again: find the cause, one more attempt, then stop and report.

## Context
- Session start: read NOTES.md and "Current handoff" only; check `git status` and the branch.
- Search before reading; read only the needed lines; keep tool output short; don't reread.
- New topic, new session. Update the handoff instead of relying on compaction.

## Testing
Match effort to risk, and say which was done: code inspection, static check (braces, keys, vanilla
syntax), in-game test, full playthrough. "Not tested in game" when that is so. Don't repeat a
passed test without a reason. Check `error.log` after in-game tests.

## Git
- `origin` is the GitHub repository. `main` holds accepted work. Pushing follows the policy below.
- Gameplay changes of medium size or more go on `task/<name>`. Merge only after any required review
  AND the user's explicit approval. The lead commits; agents don't. Never discard uncommitted work
  without asking.
- Before every commit, inspect `git diff` and `git diff --cached` as applicable. Confirm that only
  intended changes are included. Never commit unrelated or unreviewed changes (reviewed means that
  diff check, plus the reviewer where required above).
- The game loads this folder, so switch branches with the game closed.
- PowerShell may lack git on PATH:
  `$env:Path = [Environment]::GetEnvironmentVariable('Path','Machine') + ';' + $env:Path`

### Push and merge policy
- Feature branches (`task/*`): may be pushed to `origin` without separate approval, after the
  commit checks above and verifying the intended changes.
- Never force-push: force pushes, history rewriting and destructive remote operations are
  prohibited unless the user explicitly approves.
- `main`: merging into it, pushing to it or otherwise changing it requires explicit user approval.
- Other branches: pushing anything outside `task/*` requires explicit user approval.
- Verification: after every push, verify the remote commit hash and report the branch and commit.
- Uncertain state: if the remote has unexpected commits, the local branch is behind, or the push
  would not be a plain fast-forward, stop and ask.
- Pushing a feature branch does not authorize merging, publishing or releasing the mod.

## Reporting and ending
Report: what changed, files, what was tested and the result, commit, open problems. Ask only when a
design decision blocks the work. After substantial work, update "Current handoff" (and NOTES.md if
behaviour or test status changed).
