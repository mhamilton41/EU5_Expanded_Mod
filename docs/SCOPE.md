# Scope and timeline

Rewritten 15 Dec 2026 from the owner's words. Scope and timeline only; nothing here changes the mod.
Status of each item is as recorded in [STATUS.md](../STATUS.md); check it there before relying on it.

## Scope

**The mod is an overhaul of the base game (Europa Universalis V) to make it more historical and
more fun.** It starts with France and the Hundred Years' War and grows from there. The design
principles in [CLAUDE.md](../CLAUDE.md) apply to every workstream: historically grounded, not
historically inevitable; small countries have agency; losing is not the end; the simplest mechanic
that uses the game's own systems.

Long-range goal: a campaign starting 1 Jan 1337 should end up looking like the owner's 1836 target
map by 1 Jan 1836. That is one workstream, not the whole mod.

Not decided here: the mod's name and id ("French Administrative Overhaul", `french_overhaul`) still
describe the old, France-only scope. See "To decide".

## Timeline

Order inside a column is rough priority, not a promise. "Tested" means in game, as recorded in STATUS.md.

### A. Allegiance and the Hundred Years' War

| State | Milestone |
|---|---|
| Done | Phased Hundred Years' War, war 1 French treaty and England's revenge chain, Aquitaine, five-layer administration map mode |
| Done | HYW cleanup paths (tested 13 Dec) |
| Done | Allegiance Slice 1 (defecting subjects, 125% independence rule for every subject), 24-month right to end the truce, hidden loyalty labels, trust penalty, 1360 treaty fix (all tested 15 Dec) |
| In progress | Retest of "End the Truce" removing the truce on both sides (PR 17, merged, not tested) |
| Next | Missing countdown after an unscripted war end (first open bug); remaining allegiance questions (what happens after defection, how treaties affect it) |
| Later | Forfeiture (Enforced, Contested, Reversed) from the design; a release copy without dev files |

### B. Reaching the 1836 map

Decided 13 Dec: mixed push (pressure on the AI first, fallback events for the great powers), changes
live in this mod, work starts after the allegiance work. Plan: [PATH_TO_1836.md](design/PATH_TO_1836.md).

| State | Milestone |
|---|---|
| Done | Plan drafted and decisions recorded |
| Next | Step 0, no code: two more observer runs with saves at about 1450, 1575, 1650, 1750, 1836, to find why existing vanilla content stalls |
| Later | Set 1 China and Russia, Set 2 colonisation and Britain, Set 3 revolutions and the 19th century (Americas, Central Europe, Italy, Iberia, Japan) |
| Later | Fallback events for the great powers (UK, France, Russia, Austria, Prussia, Qing, USA) |

Blocked on: the baseline files named in the plan (`baseline_summary_1836.md` and the others) are not
in the repository, and the target map image was never reviewed.

### C. Roadmap from the owner (France-centred)

Versions 0.1 relationship tiers, 0.2 revenue and taxation, 0.3 appanages and fiefs, 0.4 centralization
and resistance, 0.5 English claims and Aquitaine, 0.6 war events and treaties, 0.7 Burgundy, Armagnacs
and civil war, 1.0 complete. Allegiance Slice 1 counts under 0.6. STATUS.md does not record the state of
the others, so none is marked done here.

## To decide (candidates, not proposals)

1. Does the roadmap in section C stay as written, or fold into workstreams A and B? Where does 1.0 sit
   against an overhaul with no fixed end?
2. Rename the mod (name, id, README title) now, later, or never? Changing the id affects saves.
3. Does "more fun" need its own workstream beyond the two above, and if so which areas of the base
   game are in? Candidates already implied by the docs: other great powers' wars and treaties,
   subject and diplomacy rules outside France, the AI. Nothing chosen.
4. Dominions in administration layer 3 (open question in STATUS.md).
5. Order of work: all of A before any of B, or B's Step 0 observer runs alongside A?
