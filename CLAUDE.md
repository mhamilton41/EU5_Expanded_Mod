# French Administrative Overhaul (EU5 mod)

Paradox script mod for Europa Universalis V 1.4.9. No build step, no automated tests.

## Where things are
- `README.md`: index of documents and folders.
- `STATUS.md`: current handoff, open work and questions, bugs, untested items.
- `docs/CODE_MAP.md`: which file does what, saved variables, vanilla copies.
- `docs/BEHAVIOUR.md`: how the mod behaves. Older history: `docs/history/DEVELOPMENT_ARCHIVE.md`
  (search it; never read it whole).
- `docs/TESTING.md`: console commands, logs, text overrides. Read only when testing.
- `in_game/`: script and events. `main_menu/`: localization, modifiers, icons. Prefix `fao_`.
- Vanilla game (read only): `C:\Program Files (x86)\Steam\steamapps\common\Europa Universalis V\game`

## Rules
- Files that override vanilla are full copies, listed with hashes in docs/CODE_MAP.md. Mark changes `FAO`.
- Edit script files only with the game closed. Script changes need a restart, most a new campaign.
- Keep each file's encoding (localization .yml needs UTF-8 with BOM).
- Ask first: publishing or uploading, deleting files or established mechanics, major design or
  architecture changes, new or changed saved variables, rewriting a vanilla copy, anything
  irreversible. This applies however small the change is. The one exception is a `task/*` push that
  meets the push and merge policy under Git.
- General-purpose changes (for example the independence war threshold) stay in neutral files with
  neutral names, never in an HYW-specific (`fao_hyw_*`) file or folder.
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
| Complex | new system, long event chain, unclear cause | developer; add a reviewer only with the user's approval |

- Design is a discussion between the user and the lead, one scoped question at a time with a short
  answer, kept separate from implementation. No agents for design. Use Opus only when the user
  agrees a question is hard enough.
- Settle the historical principles with the user before proposing implementation details.
- Usage budgets are stopping limits, not targets. Default: stop and report at about 300K tokens per
  task, 150K for research or design. Count total task usage including agents and retries where
  measurable; if it can't be measured reliably, say so. If a task expands beyond its scope (a simple
  question heading into tens of thousands of tokens), stop, explain why and ask to narrow it.
  Budgets set scope and when to ask; they never justify skipping necessary testing.
- Research and design: one question per session. Write the conclusion to a short file, then start a
  new session. Don't web-research and draft in the same session.

- No reviewer by default. A reviewer is required for saved-variable changes and changes to vanilla
  copies, and is used when the user asks. Never merge developer changes that required a review
  without one.
- At most one developer and one reviewer. Models: `haiku` lookups and mechanical edits, `sonnet`
  (default) implementation and review, `opus` hard debugging.
- Brief an agent with only the task, acceptance criteria, relevant paths and checks. Give the
  reviewer the requirements (user's words), the developer's summary and a diff file of the changes
  not yet reviewed.
- Rejected: one correction. Rejected again: find the cause, one more attempt, then stop and report.

## Context
- Session start: read STATUS.md only; check `git status` and the branch.
- Don't load docs/design/ALLEGIANCE_DESIGN.md, docs/TESTING.md or any file under `in_game/` unless the task
  specifically requires it.
- Search before reading; read only the needed lines; keep tool output short; don't reread.
- New topic, new session. Update the handoff instead of relying on compaction.
- Split work across threads: one thread per feature, bug or question. Keep each thread's context
  small; don't pile unrelated work into one thread. A thread that finds work outside its scope hands
  it to the coordinator instead of doing it.
- Resolve a thread automatically when its work is merged and reported (and nothing is waiting on the
  owner). Leave it open if a test or an answer is still owed.

## Testing
**Claude always tests changes in game (owner, 17 Dec 2026).** Every change to script, events,
modifiers or localization that can affect the game is tested in the game, after each change, and the
result is reported. Static checks and code inspection do not replace it. Docs-only changes are exempt.
A change is called tested only after every log in the logs folder was read, not just `error.log`.
If the test cannot be run (access refused, device unreachable), say so plainly, mark the change
"not tested in game", keep the steps in STATUS.md and run them as soon as access exists.

Match effort to risk, and say which was done: code inspection, static check (braces, keys, vanilla
syntax), in-game test, full playthrough. "Not tested in game" when that is so. Don't repeat a
passed test without a reason. Check all logs in the logs folder after in-game tests, not just `error.log`.
Claude runs the in-game tests itself; the owner does not. Where the game needs access, Claude requests
it (the 24-hour grant for Europa Universalis V) and reads every log in the logs folder afterwards. Only
when access is refused or the device cannot be reached does Claude say so plainly in the report, leave
the test steps in STATUS.md and mark the change "not tested in game". Never hand the tests to the owner
by default.

**In-game testing is automatic (owner, 15 Dec 2026).** After a gameplay change is merged, Claude does
not wait to be asked and does not hand the test steps to the owner:
1. Confirm the game is closed and the mod folder's working tree is clean, then switch the mod folder
   to `main` and pull. (The game loads the mod folder, not a worktree.)
2. Request the computer-use access it needs (Steam, Paradox launcher, the game; valid for 24 hours),
   start the game, run the STATUS.md test steps, and read every log in the logs folder.
3. Report pass or fail per feature, and what could not be tested and why. Small fixes the test shows
   go in a separate pull request, merged after the usual checks.
4. Close the game when done (only the process Claude started).
Practical notes for driving the game are in docs/TESTING.md.

## Git
- `origin` is the GitHub repository. `main` holds accepted work. Pushing follows the policy below.
- Gameplay changes of medium size or more go on a feature branch (`task/<name>`, or the branch a cloud
  session is assigned) and a pull request. Claude may merge its own pull requests into `main` once
  the checks pass (diff inspection, static check, and the reviewer where required above), one pull
  request at a time, rebasing or merging again if `STATUS.md` or another file conflicts. The
  owner authorised this on 15 Dec 2026. It does not cover saved variables or vanilla copies without
  the approval and reviewer rules above, and nothing is merged while a check is failing. Say in the
  report what was and was not tested in game. The lead commits; agents don't. Never discard
  uncommitted work without asking.
- Before every commit, inspect `git diff` and `git diff --cached` as applicable. Confirm that only
  intended changes are included. Never commit unrelated or unreviewed changes (reviewed means that
  diff check, plus the reviewer where required above).
- The game loads this folder, so switch branches with the game closed.
- After every merge to `main`, Claude updates the owner's mod folder itself, without asking: check the
  game is closed and the tree is clean (`git status`), switch the folder to `main`, pull and verify the
  commit hash. If the game is running or the tree has uncommitted work, stop and report; never discard
  work. The owner is never asked to do the switch or pull.
- Never attempt Git network operations (push, fetch, clone) from the blocked Cowork cloud VM. Use
  the established Windows Remote Control session for authorized fetches and pushes.
- PowerShell may lack git on PATH:
  `$env:Path = [Environment]::GetEnvironmentVariable('Path','Machine') + ';' + $env:Path`

### Push and merge policy
- Feature branches (`task/*`): may be pushed to `origin` without separate approval, after the
  commit checks above and verifying the intended changes.
- Never force-push: force pushes, history rewriting and destructive remote operations are
  prohibited unless the user explicitly approves.
- `main`: merging into it follows the rule under Git above. Pushing to it directly or otherwise
  changing it (no pull request) still requires explicit user approval.
- Other branches: pushing anything outside `task/*` requires explicit user approval, except the
  branch a cloud session is assigned.
- Verification: after every push, verify the remote commit hash and report the branch and commit.
- Uncertain state: if the remote has unexpected commits, the local branch is behind, or the push
  would not be a plain fast-forward, stop and ask.
- Pushing a feature branch does not authorize merging, publishing or releasing the mod.

## Reporting and ending
Report: what changed, files, what was tested and the result, commit, open problems. Ask only when a
design decision blocks the work. After substantial work, update STATUS.md (and docs/BEHAVIOUR.md if
behaviour or test status changed).
