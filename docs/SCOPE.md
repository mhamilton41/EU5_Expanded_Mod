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
| Done | "End the Truce" removes the truce on both sides (PR 17); passed the in-game retest on 15 Dec |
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

### C. Roadmap (owner, France-centred)

Decided 15 Dec 2026: the roadmap stays as the owner wrote it, with two additions. **1.1 is the 1836 end
date and historical content** (workstream B). **2.1 is the "fun" content** (workstream D). The mod's own
version is 0.5.0. STATUS.md does not track state by roadmap version; the "State" column is a reading of
STATUS.md and BEHAVIOUR.md, not a record the owner has confirmed.

The roadmap reads in three stages. Versions 0.x build the French and English systems, 1.0 closes them,
1.x widens the mod to the whole world, and 2.x adds fun content on top.

**Stage 1: the French and English systems (0.1 to 1.0)**

| Version | Theme | State |
|---|---|---|
| 0.1 | Relationship tiers (who is whose subject, and how) | Built: five-layer administration map mode with tier labels. The dominion layer is still open (see "Still open") |
| 0.2 | Revenue and taxation (what the crown actually collects) | Not built, nothing recorded |
| 0.3 | Appanages and fiefs (land held from the crown) | Little: they only sit in layer 3 of the map mode; no appanage mechanic |
| 0.4 | Centralization and resistance (the crown pulling power in, and the pushback) | Little: -10% max control on French crown land in layer 2, and the hidden loyalty labels; no centralization mechanic |
| 0.5 | English claims and Aquitaine | Built and tested: Aquitaine, phased Hundred Years' War |
| 0.6 | War events and treaties | Built and tested: war 1 treaty, England's revenge chain, allegiance Slice 1 (defecting subjects, 125% independence rule), 24-month right to end the truce, trust penalty, hidden loyalty labels, 1360 treaty fix. The "End the Truce" fix (PR 17) passed its in-game retest on 15 Dec. Open: the missing countdown after an unscripted war end (first open bug) |
| 0.7 | Burgundy, Armagnacs and civil war | Not built as a feature (Burgundy and Armagnac appear in the war chain only) |
| 1.0 | Complete: the French and English systems above, built and tested | Not reached |

**Stage 2: the whole world (1.1)**

| Version | Theme | State |
|---|---|---|
| 1.1 | The 1836 end date and historical content: a 1337 campaign should look like the owner's 1836 target map on 1 Jan 1836 (workstream B above) | Plan drafted and decisions recorded; Step 0 (vanilla observer runs) is next; no script written |

1.1 follows 1.0 in the roadmap, but its Step 0 needs no mod and does not wait for the allegiance work
(owner, 15 Dec). What goes inside 1.1 is in [PATH_TO_1836.md](design/PATH_TO_1836.md): Sets 1 to 3 and the
fallback events for the great powers.

**Stage 3: fun (2.1)**

| Version | Theme | State |
|---|---|---|
| 2.1 | Fun content (workstream D below) | To define. Nothing is planned until the owner defines it |

**Proposals, not decided.** These are suggestions for the owner to accept, change or drop. None is on the
roadmap yet.

1. Define 1.0 as "0.1 to 0.7 built and tested", so the version means something. Today it has no
   definition, and the overhaul has no fixed end.
2. Close 0.1 by moving dominions to layer 4 (the owner's tentative view), in the script and the map mode.
3. Add a 0.8 "Allegiance follow-through" for the allegiance work that no version covers: what happens
   after defection, how treaties affect it, and forfeiture (Enforced, Contested, Reversed). Today it sits
   under workstream A as "Next" and "Later".
4. Make a release copy of the mod without dev files a condition of 1.0 (today "Later" under A).
5. Split 1.1 into one version per step of PATH_TO_1836.md (1.1 observer runs, 1.2 Set 1, and so on) so
   progress shows in the version number. This would need the owner's say on numbering.

### D. More fun (roadmap 2.1)

Its own workstream (owner, 15 Dec 2026), and roadmap version 2.1. **To define.** The owner has not said
which parts of the base game or which features are in, and none are proposed here. Nothing is planned
until the owner defines it. To decide, before any feature is listed:

- What in the base game feels boring, tedious or unfair, and which of those are in scope.
- Whether "fun" means new decisions, a stronger AI, less busywork, or something else.
- Which regions or eras come first, or whether it applies to the whole map.
- How it fits the design principles (the AI can use it, losing is not the end).

## Decided by the owner, 15 Dec 2026

1. Roadmap: stays as written (0.1 to 0.7, 1.0), with 1.1 = the 1836 end date and historical content and
   2.1 = fun content added. Wording and ordering refreshed in section C; the proposals there are not decided.
2. Name: EU5 2.0 (display name only, see Scope). Whether to also change the id is asked, not decided.
3. "More fun" is its own workstream (D), to define.
4. Dominions: the owner's tentative view ("I would say layer 4, I think") is administration layer 4,
   because they are more autonomous than vassals (his example: the Dominion of Canada). Not final, and
   not built: the script and the map mode still put dominions in layer 3.
5. Order of work: the 1836 observer runs use a vanilla game with no mods, so they do not wait for the
   allegiance work.

## Still open

1. The five proposals at the end of section C (what 1.0 means, a 0.8 for allegiance follow-through, and so
   on). The roadmap itself is decided.
2. Also change the mod id and folder name (affects saves and the installed folder)? Not planned.
3. Dominion layer, final answer (layer 4 if the owner confirms), then the script and map mode change.
4. What goes in workstream D (roadmap 2.1).
