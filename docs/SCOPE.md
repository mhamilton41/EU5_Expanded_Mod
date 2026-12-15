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
| Next | Missing countdown after an unscripted war end (first open bug, roadmap 0.6); remaining allegiance questions (what happens after defection, how treaties affect it), roadmap 0.9 |
| Later | Forfeiture (Enforced, Contested, Reversed) from the design (roadmap 0.9); a release copy without dev files (a condition of roadmap 1.0) |

### B. Reaching the 1836 map

Decided 13 Dec: mixed push (pressure on the AI first, fallback events for the great powers), changes
live in this mod, work starts after the allegiance work. Plan: [PATH_TO_1836.md](design/PATH_TO_1836.md).
On the roadmap this workstream is versions 1.1 to 1.5 (section C).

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

Decided 15 Dec 2026, in two rounds. First the roadmap stayed as the owner wrote it (0.1 to 0.7, 1.0), with
1.1 and 2.1 added. Then the owner answered the five proposals: 1.0 is defined, 0.8 (control rework) and 0.9
(allegiance follow-through) are added, 1.1 is split into one version per step of the 1836 plan, and 2.1 is
split too. The mod's own version is 0.5.0. STATUS.md does not track state by roadmap version; the "State"
column is a reading of STATUS.md and BEHAVIOUR.md, not a record the owner has confirmed.

The roadmap reads in three stages. Versions 0.x build the core systems, 1.0 closes them, 1.x widens the
mod to the 1836 world, and 2.x adds fun content on top.

**Stage 1: the core systems (0.1 to 1.0)**

| Version | Theme | State |
|---|---|---|
| 0.1 | Relationship tiers (who is whose subject, and how) | Built: five-layer administration map mode with tier labels, France and England first. The dominion layer is not moved for now (owner, 15 Dec). **Depends on 0.8:** 0.1 may be revisited once control, proximity and cores are reworked |
| 0.2 | Revenue and taxation (what the crown actually collects) | Not built, nothing recorded |
| 0.3 | Appanages and fiefs (land held from the crown) | Little: they only sit in layer 3 of the map mode; no appanage mechanic |
| 0.4 | Centralization and resistance (the crown pulling power in, and the pushback) | Little: -10% max control on French crown land in layer 2, and the hidden loyalty labels; no centralization mechanic |
| 0.5 | English claims and Aquitaine | Built and tested: Aquitaine, phased Hundred Years' War |
| 0.6 | War events and treaties | Built and tested: war 1 treaty, England's revenge chain, allegiance Slice 1 (defecting subjects, 125% independence rule), 24-month right to end the truce, trust penalty, hidden loyalty labels, 1360 treaty fix. The "End the Truce" fix (PR 17) passed its in-game retest on 15 Dec. Open: the missing countdown after an unscripted war end (first open bug) |
| 0.7 | Burgundy, Armagnacs and civil war | Not built as a feature (Burgundy and Armagnac appear in the war chain only) |
| 0.8 | Control, proximity and cores rework, so the whole world follows the relationship tier list (0.1) and the player can see it | Design draft written (15 Dec): [CONTROL_REWORK_0_8.md](design/CONTROL_REWORK_0_8.md), decided: display first (D1), distance now and proximity later (D2), vanilla subject level (D5), remove core status and keep claims (D4); D3 control and integration effects decided in six parts (see [CONTROL_EFFECTS_0_8_D3.md](design/CONTROL_EFFECTS_0_8_D3.md)); the remaining step is a device read for unknowns U1 to U9. Nothing built; vanilla files read 15 Dec: [VANILLA_CONTROL_FINDINGS.md](design/VANILLA_CONTROL_FINDINGS.md) |
| 0.9 | Allegiance follow-through: what happens after defection, how treaties affect it, forfeiture (Enforced, Contested, Reversed) | Not built. Design work exists in [ALLEGIANCE_DESIGN.md](design/ALLEGIANCE_DESIGN.md); forfeiture research is merged. Placeholder number, see below |
| 1.0 | Complete: 0.1 to 0.9 built and tested in game, and a clean release copy of the mod without dev files | Not reached |

**0.8 in the owner's words.** The entire world should follow the relationship tier list from 0.1, and it
should be obvious to the player. That means reworking control, proximity and cores, which are base game
systems that decide how much a ruler really holds of a province. This is a rework of general rules, so any
change goes in neutral files with neutral names, not in a Hundred Years' War file (CLAUDE.md rule).
Nothing is designed yet. Before any mechanic is proposed, the historical principles are settled with the
owner, one scoped question at a time. Likely to need approval: vanilla copies, saved variables.

**Why 0.1 waits on 0.8.** The tier list says who holds what from whom. Control, proximity and cores decide
what that holding is worth in a province, so a tier list built first would have to be redone. Because of
this the owner chose not to close 0.1 by moving dominions to layer 4 for now (see "Decided").

**0.9 numbering.** The owner asked for 0.8 to be the control rework, so allegiance follow-through takes 0.9.
That number is a placeholder and can be reordered. Its content was open work under workstream A, with
forfeiture last.

**Stage 2: the 1836 world (1.1 to 1.5)**

One version per step of [PATH_TO_1836.md](design/PATH_TO_1836.md) (workstream B above). 1.x follows 1.0 in the
roadmap, but 1.1 (observer runs) needs no mod and does not wait for the allegiance work (owner, 15 Dec).
Numbering inside the plan is a first reading and can be reordered.

| Version | Theme | State |
|---|---|---|
| 1.1 | Step 0: vanilla observer runs (no mods), with saves at about 1450, 1575, 1650, 1750 and 1836, to find why existing vanilla content stalls | Started 15 Dec. Code inspection done, run work sheet written; no run recorded |
| 1.2 | Set 1: China and Russia | Not started, no script written |
| 1.3 | Set 2: colonisation and Britain (United Kingdom, earlier Australia and India) | Not started, no script written |
| 1.4 | Set 3: revolutions and the 19th century (Americas, Central Europe, Italy, Iberia, Japan) | Not started, no script written |
| 1.5 | Fallback events for the great powers (UK, France, Russia, Austria, Prussia, Qing, USA) | Not started, no script written. In the plan these come alongside the pressure changes, so they may be built in each set instead; to confirm when 1.2 starts |

**Stage 3: fun (2.1 to 2.3)**

Workstream D below. **Every 2.x item is to define.** Nothing is planned until the owner defines it, and no
feature is proposed here. The three versions only reserve room, so progress can show in the version number.

| Version | Theme | State |
|---|---|---|
| 2.1 | What needs fixing: what in the base game feels boring, tedious or unfair | To define |
| 2.2 | The first batch of fun content, and which regions or eras it covers | To define |
| 2.3 | The rest of the fun content | To define |

### D. More fun (roadmap 2.1 to 2.3)

Its own workstream (owner, 15 Dec 2026), and roadmap versions 2.1 to 2.3. **To define.** The owner has not said
which parts of the base game or which features are in, and none are proposed here. Nothing is planned
until the owner defines it. To decide, before any feature is listed:

- What in the base game feels boring, tedious or unfair, and which of those are in scope.
- Whether "fun" means new decisions, a stronger AI, less busywork, or something else.
- Which regions or eras come first, or whether it applies to the whole map.
- How it fits the design principles (the AI can use it, losing is not the end).

## Decided by the owner, 15 Dec 2026

1. Roadmap: the owner's 0.1 to 0.7 stay, with the later answers below (item 6) added. Wording and ordering
   are in section C.
2. Name: EU5 2.0 (display name only, see Scope). Whether to also change the id is asked, not decided.
3. "More fun" is its own workstream (D), to define.
4. Dominions: the owner's tentative view was administration layer 4, because they are more autonomous than
   vassals (his example: the Dominion of Canada). Later the same day: **not now.** 0.1 is not closed by
   moving dominions. The script and the map mode still put dominions in layer 3, and 0.1 may be revisited
   after 0.8.
5. Order of work: the 1836 observer runs use a vanilla game with no mods, so they do not wait for the
   allegiance work.
6. Answers to the five roadmap proposals (15 Dec, evening):
   1. 1.0 is defined as "built and tested". Yes. Because 0.8 and 0.9 sit below 1.0, 1.0 now means 0.1 to
      0.9, not 0.1 to 0.7 as first proposed (flagged to the owner).
   2. Close 0.1 by moving dominions to layer 4: no, for now. Instead the whole world should follow the
      relationship tier list, and it must be obvious to the player. New **0.8: control, proximity and cores
      rework**, because it affects 0.1.
   3. Allegiance follow-through: yes, as **0.9** (the owner asked for 0.8 to be the control rework; 0.9 is a
      placeholder number).
   4. A clean release copy of the mod without dev files is a condition of 1.0: yes.
   5. 1.1 splits into one version per step of the 1836 plan (1.1 to 1.5), and 2.1 splits into 2.1 to 2.3:
      yes. The 2.x versions are all to define, with no features invented.

## Still open

1. What 0.8 contains. The owner's goal is set (the whole world follows the tier list, obviously to the
   player); the mechanics are not. The first step is a design discussion, one scoped question at a time.
2. Also change the mod id and folder name (affects saves and the installed folder)? Not planned.
3. Dominion layer: parked until 0.8. Revisit 0.1 after it.
4. What goes in workstream D (roadmap 2.1 to 2.3).
5. Order of work between 0.8, 0.9 and 1.1 (Step 0 is the only item that can start without the others).
