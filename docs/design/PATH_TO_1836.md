# Path to the 1836 map (plan draft, 13 Dec 2026)

Goal: a campaign starting 1 Jan 1337 should reach the owner's target map by 1 Jan 1836.
Status: plan under discussion. The owner's decisions are under "Decided". Nothing is built.

## Evidence and its limits

- One unmodded observer run, read from the Timeline viewer (colours and large labels only).
  One run cannot separate bad luck from a mechanism that never works.
- Ranked from the written comparison table; the target map image itself was not reviewed.
- The viewer probably hides unions and subjects: the run notes show no English land in France even in
  1337, although Aquitaine starts under England's ruler. Check "missing" Portugal the same way.
- The source files (baseline summary, comparison table, run notes) are not in this repository.

## Gaps, largest first

| # | Gap at 1836 | What the run did |
|---|---|---|
| 1 | No Qing China | Ming held China from about 1382 to 1572, then broke up and nobody reunited it |
| 2 | No United States, Mexico, Brazil or Latin American republics | Colonies from about 1540, many small states, no independence wave |
| 3 | No United Kingdom or British Empire (including India) | England stayed insular; Australia empty until about 1900 |
| 4 | Russia is small | Russia appeared about 1640, but a huge "Kyivan Tsardom" holds the steppe |
| 5 | No 1836 Central Europe (Prussia, Austria, Italian states, partitioned Poland) | Nearly unchanged for centuries; Austria late |
| 6 | No Portugal; Spain holds North Africa | One Crown of Spain |
| 7 | Japan not unified | Fragmented, later "Kamo" dominant |
| 8 | Smaller: Ottomans and Egypt, Persia and Central Asia, South-East Asia | Reshaping needed |

## What the base game already has (1.4.9, code inspection only)

- The game already ends on 31 December 1836 (`loading_screen/common/defines`).
- Formable countries exist for China, Russia, Britain, USA, Japan, Manchu, Prussia, Germany, Italy
  and others (`common/formable_countries/00_formable_countries.txt`).
- Qing: event `flavor_mch.17` forms China for a Jurchen-culture `MCH`, only when the Middle Kingdom
  organisation is gone or `MCH` leads it. The run had "Imperial Manchu Tribes" and later "Later Jin",
  but no Qing. Why is not known.
- Japan is formed when the Sengoku situation ends.
- Britain requires the Hundred Years' War situation to have ended. This mod changes that war, so check
  that it always ends the situation.
- Situations exist for the revolution and colonial revolutions, both from the Age of Revolutions.

So the first job is to find why existing content stalls, not to write new history.

## Proposed order

**Step 0, no code.** Two more observer runs with saves at about 1450, 1575, 1650, 1750 and 1836.
Record: has the Hundred Years' War ended; does `MCH` exist and who leads the Middle Kingdom; who holds
the steppe; has Sengoku ended; how loyal and "enlightened" are the colonies.

**Set 1: China and Russia.** The two largest land gaps with a vanilla path that got partway. Both are
mostly settled by about 1650 and neither depends on the other sets.

**Set 2: colonisation and Britain** (UK, earlier Australia, India). Later gaps depend on it.

**Set 3: revolutions and the 19th century** (Americas, Central Europe, Italy, Iberia, Japan).

## Needs the owner's approval

1. Where this sits against the roadmap.
2. Per change, later: overriding any vanilla file, new saved variables, any forced border transfer
   (fallback events included).

## Decided

**How hard the mod pushes (owner, 13 Dec 2026): mixed.** Pressure first (remove blockers, weight the
AI), with fallback events for a few anchor outcomes.

**Which outcomes get a fallback event (owner, 13 Dec 2026): "all the great powers".** Read as the
United Kingdom, France, Russia, Austria, Prussia, Qing China and the United States.

**Where the worldwide changes go (owner, 13 Dec 2026): in this mod.**

**Timing (owner, 13 Dec 2026):** the Step 0 observer runs, and so the rest of this plan, start after
the Hundred Years' War retests and the allegiance work. No open question until then.
