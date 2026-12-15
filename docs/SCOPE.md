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

Name (owner, 15 Dec 2026): the mod is called **EU5 2.0**. Only the display name changed (README title and
`.metadata/metadata.json` `name`). The mod id `french_overhaul`, the folder name and the `fao_` script
prefix are unchanged on purpose, because changing them could break saves and the installed folder.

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

Observer runs (owner, 15 Dec 2026): the owner already did a vanilla (no mods) run, so the Step 0
observer runs need no mods and no longer wait for the allegiance work. The baseline files from that run
are in [docs/baseline/](baseline/README.md) (summary, comparison table, run notes). The target map image
(`target_map_1836.png`) is not in the repository or the project files, and was never reviewed here.

### C. Roadmap from the owner (France-centred)

The owner asked on 15 Dec 2026 to see this again before deciding whether it stays as written. The
mod's own version is 0.5.0. STATUS.md does not track state by roadmap version; the "State" column is a
reading of STATUS.md and BEHAVIOUR.md, not a record the owner has confirmed.

| Version | Theme | State |
|---|---|---|
| 0.1 | Relationship tiers | Built: five-layer administration map mode with tier labels (dominion layer still open, see below) |
| 0.2 | Revenue and taxation | Not built, nothing recorded |
| 0.3 | Appanages and fiefs | Little: they only sit in layer 3 of the map mode; no appanage mechanic |
| 0.4 | Centralization and resistance | Little: -10% max control on French crown land in layer 2 and the hidden loyalty labels; no centralization mechanic |
| 0.5 | English claims and Aquitaine | Built and tested: Aquitaine, phased Hundred Years' War |
| 0.6 | War events and treaties | Built, tested: war 1 treaty, England's revenge chain, allegiance Slice 1, 1360 fix. The End the Truce retest (PR 17) is outstanding |
| 0.7 | Burgundy, Armagnacs and civil war | Not built as a feature (Burgundy and Armagnac appear in the war chain only) |
| 1.0 | Complete | Not reached |

### D. More fun

Its own workstream (owner, 15 Dec 2026). **To define.** The owner has not said which parts of the base
game or which features are in, and none are proposed here. Nothing is planned until the owner defines it.

## Decided by the owner, 15 Dec 2026

1. Roadmap: keep it visible; he wants to look at it again (section C) before saying whether it stays.
2. Name: EU5 2.0 (display name only, see Scope). Whether to also change the id is asked, not decided.
3. "More fun" is its own workstream (D), to define.
4. Dominions: the owner's tentative view ("I would say layer 4, I think") is administration layer 4,
   because they are more autonomous than vassals (his example: the Dominion of Canada). Not final, and
   not built: the script and the map mode still put dominions in layer 3.
5. Order of work: the 1836 observer runs use a vanilla game with no mods, so they do not wait for the
   allegiance work.

## Still open

1. Does the roadmap in section C stay as written, or fold into workstreams A and B? Where does 1.0 sit
   against an overhaul with no fixed end?
2. Also change the mod id and folder name (affects saves and the installed folder)? Not planned.
3. Dominion layer, final answer (layer 4 if the owner confirms), then the script and map mode change.
4. What goes in workstream D.
