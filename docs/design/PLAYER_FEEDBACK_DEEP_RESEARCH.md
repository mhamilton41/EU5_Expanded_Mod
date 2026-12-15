# Player feedback on EU5 proximity, cores, integration and control: deep research

Status: research only (15 Dec 2026). Nothing built, no script read or changed. Wider follow-up to
[PLAYER_WISHES_INTEGRATION_CONTROL.md](PLAYER_WISHES_INTEGRATION_CONTROL.md) (PR 29, about ten threads),
which this file does not replace. Feeds the 0.8 design ([CONTROL_REWORK_0_8.md](CONTROL_REWORK_0_8.md)).

## 0. How to read this

- **Players** = what people actually wrote (forum, Reddit, Steam, mod authors). **Paradox** = developer
  diaries and patch notes. **Inference** = my reading, not a source. They are kept apart.
- "Sources" counts distinct threads or mods in this research that raise the idea. It is not a vote. Reddit
  numbers are upvotes on the post or comment as they were when read.
- Limits, stated plainly:
  - Reddit keyword search was poor (it matches body words), so threads were found by title filtering, and only the
    first 12 to 18 top-level comments of each were read. Forum threads were read in part (the fetch tool cuts
    long pages near 100,000 characters).
  - One Reddit post (a translated Chinese player's essay, [r/EU5 1tibmlt](https://www.reddit.com/r/EU5/comments/1tibmlt/),
    "The Proximity-Control-Prosperity System and the Core System Overlap") could not be read: the Reddit route
    returned no body and a mirror site was blocked. Only its title is known.
  - The wiki pages are stored copies. The 1.1, 1.3 and 1.4 pages say those patches were "not officially
    released" and were superseded by 1.1.9, 1.3.10 and 1.4.5. The newest mod I saw is built for 1.4.10. The mod targets
    1.4.9, so a few numbers may differ from it.
  - Third-party "guides" (gamerblurb.com, a pages.dev "wiki") read like generated text and contradict the
    official wiki (the pages.dev page says integration takes 365 to 730 days). I did not use them for facts.

## 1. The strongest findings

1. **Paradox is already rebuilding integration and coring for 1.5** (Tinto Talks #134, 2 Dec 2026, a dev build,
   numbers may change). Integration and coring become two passive monthly progress bars. The cabinet actions become
   a +33% boost, not the engine. Cores become stable and are no longer lost when the culture share moves. Speed
   depends on culture, religion and control. A province with your culture and religion goes from Conquered to Core
   in about 25 to 29 years; one with neither takes about 55 years to integrate and close to 100 to core. A new
   Overextension (based on unintegrated wealth) halves integration speed and stops coring when full. This
   answers Matthew's "no cabinet members" complaint in vanilla's own direction, and it means a mod rework on
   1.4.9 will be overtaken. See section 2.
2. **Nobody asks Paradox to delete the core step, but many ask for it to stop mattering for control.** Four
   mods and about five discussion threads want "integrated" to give nearly what "core" gives (section 3).
   Paradox's answer in 1.5 is the opposite: keep three levels and make the last one automatic and stable.
3. **Low control on conquest is a trap, not a delay.** Land at 0 control cannot be assimilated or converted, so
   it stays at 0 (Steam, Krozan). The official wiki shows the gap: Conquered is -10% max control, Integrated
   +5%, Core +20%, and proximity adds up to +75%. Players escape by releasing the land as a subject and
   annexing it later (about six sources), which Paradox says it is closing (section 5).
4. **The most common proximity fix is local anchors**: cities, towns, forts and governors as proximity sources
   (six new threads plus six in PR 29, and four mods). Two mods already give towns, cities and megalopolises
   +20/+30/+80 local proximity (section 6).
5. **Players also push back on easy control.** The Russia proximity-cost nerf drew 1,700 upvotes of approval
   ("I think this is fine"). The strongest argument against any boost is that it recreates EU4 blobbing.
6. **The AI ignores all of this.** Its conquest desire uses distance from the capital, not proximity (1,158
   upvotes), it takes enclaves at 0 control for 50 years, and it never reunites lands (section 7).

## 2. What Paradox has said and done (official, not players)

**Official wiki, current rules** ([Control](https://eu5.paradoxwikis.com/Control),
[Integration](https://eu5.paradoxwikis.com/Integration)):
- Maximum control = proximity (0 at 0, +75% at 100) minus up to 10% for low average satisfaction, plus status
  (Conquered -10%, Integrated +5%, Core +20%), plus rank (Town +5%, City +10%), plus buildings (Council Hall,
  Minting Office). Tax is multiplied by control.
- Proximity falls along the cheapest path from the capital. Land step base cost 40; gravel/paved/modern/rail
  roads cut it by 20/25/30/35; a river cuts 28. Terrain: hills and forest -25%, mountains and jungle -50%,
  wetlands -25%. Local sources: Local Governor 80, Naval Governor 80, King's Manor 50 (the 1.2 patch notes
  say English King's Manor was set to 20; the page and the notes disagree, so check the game files).
- Core needs 50% or more primary or accepted culture pops. Only primary and accepted pops grow in Core land.
- Conquered: +50% separatism, -20 assimilation and conversion speed. Cabinet "Integrate Province" is the
  only way to move conquered land forward.

**Patch history on these systems:** 1.1 bailiffs +20% control instead of proximity, proximity became a speed,
a road gives +10% integration speed (1.2), mountain penalties eased for some nations. 1.2: core status became dynamic
(cores are lost when the primary or accepted share falls), temples lost +5% control.
1.3: renamed "Proximity Speed" to "Proximity Efficiency", subject loyalty and annexation fixes. 1.4: occupied land
has a 10% control floor and levies scale with control, Conquest Migrations, weaker "swarm of small subjects"
loyalty ([1.1](https://eu5.paradoxwikis.com/Patch_1.1), [1.2](https://eu5.paradoxwikis.com/Patch_1.2),
[1.3](https://eu5.paradoxwikis.com/Patch_1.3), [1.4](https://eu5.paradoxwikis.com/Patch_1.4)).
A reduction of Russia's proximity-cost advantage is compared in r/EU5 1peup68; I did not find which patch made it.

**[Tinto Talks #134, Integration and Coring](https://forum.paradoxplaza.com/forum/developer-diary/tinto-talks-134-integration-and-coring.1952826/)**
(1.5 dev build). Problems named by Paradox: the cabinet slot "permanently frozen" by integration, coring binary
at 50% (49% and 51% behave completely differently), and religion and control having no effect. Changes:
- Two passive progress bars (Conquered to Integrated, Integrated to Core), automatic, stalled only by
  occupation or negative progress. At 100% control, culture and religion: 0.55/month integrating, 0.6/month coring.
- Cabinet actions stay as a +33% boost on step 1 only.
- Cores are stable once earned. Annexable subjects build integration progress while waiting; annexing a union
  junior keeps its land Integrated.
- Overextension (new, EU4-like): based on wealth not yet integrated. Full means integration 50% slower, coring
  stopped, cabinet efficiency and influence halved. Paradox calls it a "soft cap" it may tune.
- The 1.5 and "Old Alliance" release is projected for about May 2027 ([roadmap article](https://vortexgaming.io/en/postdetail/1283008)),
  which lists "territorial integration" among its other changes.

**Player replies on the diary** (about 14 posters, on the pages I could read):
- Positive: culture, religion and the free cabinet slot (alexgmcm, LordThanatos, MrMess85).
- Nerexa: the slot was not the real problem; it is "a pure waiting game with little agency", and prefers dropping
  core states, a 0 to 10% control bonus by accepted-culture ratio, and garrisoned armies for control.
- One Proud Bavarian: overextension is "a punishment mechanic by every part of its design" with no lever.
- Kotyk-durkotyk and peteoj: counting only primary and accepted pops is ahistorical and forces assimilation;
  religion should matter more than culture; cores should give a permanent casus belli.
- Marcelohss13032000: much harsher overextension, especially for the AI, to curb border-gore.
- Fluffy_Fishy: scattered maritime republics cannot show meaningful control.
- Togelic: what happens to cores when another country conquers them?

## 3. Cores

| # | Idea | Sources | Notes |
|---|---|---|---|
| CO1 | Integrated land should give (nearly) what core gives, so the core step stops being a second wait | 4 mods, plus Steam thread (Knarral), Tinto reply (Nerexa), PR 29 F1/F2/F4 | See below |
| CO2 | The cultural rule for cores is wrong (a conquered land held for decades is not "your" land only if the culture matches) | Better Integrated Locations; Riukus, Kotyk-durkotyk, peteoj, Dorevai ([integration thread](https://forum.paradoxplaza.com/forum/threads/the-issue-with-integration-and-as-a-result-the-need-for-subjects.1889381/)); Rubicon mod; Integration Hotfix mod; Hatsefiets mod | About 9 |
| CO3 | Replace binary cores with a gradual bar driven by culture, religion, control | [vortexgaming proposal](https://vortexgaming.io/en/postdetail/950856); Paradox 1.5 | Paradox adopted it |
| CO4 | Cores should carry specific benefits (casus belli, vision, easier assimilation), not a control bonus | Hatsefiets mod; peteoj | 2 |
| CO5 | Core status should be earned by time (own it 50 to 100 years after integration) | Better Integrated Locations | 1 |

**Players on removing the control bonus of cores (CO1).**
- [Better Integrated Locations](https://steamcommunity.com/workshop/filedetails/?id=3721315866): makes integrated
  equal to core for control "so players are not encouraged to have all their cabinet members destroying cultures
  left and right for cores". It argues the core control bonus is "way too high" and notes it could not change
  the coring condition because it seemed hardcoded.
- [Cores, control and satisfaction rework](https://steamcommunity.com/sharedfiles/filedetails/?id=3729624759)
  (Hatsefiets): integration no longer affects max control; conquered land integrates after 1 month; satisfaction
  gives up to +20 control "to compensate for cores no longer giving control"; cores now only give easier
  conversion, vision when occupied, and a casus belli when conquered. Steam shows this mod as removed for a
  guideline violation and incompatible with the current game, so treat it as an idea, not a working base.
- [1.3.x Integration Hotfix](https://steamcommunity.com/workshop/filedetails/?id=3721516330): Integrated max
  control +15%, monthly control +0.05%, drops the -10 assimilation penalty, "integrated territories function
  much closer to core territories".
- [Proximity and Control Improvements](https://steamcommunity.com/workshop/filedetails/?id=3731574610):
  Integrated max control +10% (from +5%), +0.001 monthly control.
- [1.4 Faster Expansion](https://steamcommunity.com/workshop/filedetails/?id=3732853935): Integrated +20% max
  control, Core +40% (raises both).
- Steam, [1.2.1 culture cooldown thread](https://steamcommunity.com/app/3450310/discussions/0/841753627754368580/):
  Knarral says control penalties on uncored land are ahistorical and double-count, "there should be no difference
  between core and integrated for control". Toblm replies low control models banditry and tax evasion.
- Paradox forum, [Control Rework Ideas](https://forum.paradoxplaza.com/forum/threads/control-rework-ideas-cores-population-satisfaction-regulars-and-forts.1924717/)
  (PR 29, F4): remove cores entirely, move the bonus to satisfaction and military presence.

**Players against removing cores:** replies on F4 say EU4 cores had real costs and CK3 control falls after
conquest and recovers county by county. Wiki note: cores also drive the "Return Core" peace treaty, which
1.1 and 1.2 reworked, and 1.2 made selling cores costly. **Inference:** if cores were removed, something
must still carry the claim role (return-core demands, reversion after a collapse) and the pop-growth rule. The
mods above keep the core flag and only cut its control value.

**Inference on Matthew's lean:** across all sources, the safest reading is "remove cores as a control gate"
(CO1, CO4) and not "remove cores as a data flag". No source I found argued for deleting the flag.
Which of those is wanted is a design question for the next step.

## 4. Control on conquered land (France, 0 control)

**Players.**
- "They just sit there at 0 control for 50 years just blocking me" (1,915 upvotes, [r/EU5 1osedgu](https://www.reddit.com/r/EU5/comments/1osedgu/));
  top reply wants peace deals that disconnect land to be disliked by the AI.
- Cajun_Creole (271 upvotes, same thread): "0 control should have more penalties, rebellions should grow over time."
  This is the opposite wish and shows the community is split.
- Steam, [How do you stop endless revolts](https://steamcommunity.com/app/3450310/discussions/0/572679917415898839/):
  integration over 50 years and eastern land at 0% control. Krozan: land at 0% control cannot be assimilated or
  converted. Replies: release it as a fiefdom, integrate, annex later (tonypa, mikemonger, Azunai).
- Steam, 1.2.1 thread: General Kuroi says the new core mechanic means they cannot gain control, so they cannot
  even convert their starting cores.
- Forum, [The issue with integration](https://forum.paradoxplaza.com/forum/threads/the-issue-with-integration-and-as-a-result-the-need-for-subjects.1889381/)
  (Dec 2025): a province taken in 1352 was about 40% integrated by 1369; "integrated land gave no use because control
  modifiers drop it to zero". The poster says releasing and annexing would core it in about 25 years.
- Paradox, 1.4: 10% control floor on occupied land, so something is produced.

**Players: ideas for control after conquest.**

| # | Idea | Sources |
|---|---|---|
| K1 | Raise integrated and core control (see CO1), so a held province is usable | 5 mods, 3 threads |
| K2 | Make control a driver of integration speed, not culture alone | Dorevai, Don Gaming; Paradox 1.5 does this |
| K3 | A recovering "newly conquered" state (PR 29: F6) | PR 29 only; the mods use the flat -10% Conquered status |
| K4 | Local anchors in conquered land: fort, city or governor gives instant proximity | forum 1870265, 1858673, 1752951; Reddit 1otlk8q, 1pf41ye |
| K5 | Vassal or fiefdom as the intended way to hold distant land | Reddit 1p0wix2 (1,931 upvotes: a vassal Sardinia gives 20 ducats where owned land would give 3 at 10 control); grathad, "the most realistic anti-blobbing mechanic of any PDX title" |
| K6 | Satisfaction as a control source | Hatsefiets mod; wiki already has -10% at 0 satisfaction; PR 29 F1/F3/F4/S1 |

Reddit ["I almost had to call this game quits"](https://www.reddit.com/r/EU5/comments/1p2w46s/) (1,984 upvotes, a Korea player who took
the Chinese coastline with a cheap war goal) shows the opposite failure: the player was fine on land
but bankrupted by upkeep. Top replies (1,231, 341) say that is just what swallowing too much should cost.
**Inference:** both outcomes, "useless 0 control" and "bankrupt overreach", come from the same missing middle: a
clear, finite path from Conquered to usable.

## 5. Integration

| # | Idea | Sources |
|---|---|---|
| IN1 | Integration is far too slow, especially early (50 to 100 years) | Reddit 1ovrlsp, 1p78d59 (PU "300-400 years"), forum 1889381, Steam 572679917415898839, vortexgaming 950856, Tinto #134 itself; 5 mods; PR 29 R1/R2/R3/F5 |
| IN2 | Make it passive/autonomous, off the cabinet | Autonomous Integration mod; Paradox 1.5; PR 29 I2 |
| IN3 | Release-and-annex is the meta, and it undermines integration | Steam 572679917415898839, forum 1889381, Reddit 1p78d59; PR 29 R2/R3/F5; Paradox 1.5 addresses it |
| IN4 | Speed should come from control and accepted culture, not tradition alone | Dorevai, Don Gaming, pipn123, Nerexa; Paradox 1.5 |
| IN5 | Overextension is punishing with no lever | One Proud Bavarian; MrMess85, Thrudgelmir2333 (disloyal fiefdoms) |

Mods on integration (all unverified for balance):
- [Autonomous Integration](https://steamcommunity.com/workshop/filedetails/?id=3723631469) (1.4): removes the
  cabinet action. Monthly progress = base (only next to integrated/core land or one sea zone away) x proximity x
  cultural opinion x religious tolerance x tech x an area-tech multiplier (currently 3x). Hard cap of 100 years,
  capitals instantly integrated. Spread outward from existing integrated land.
- Faster Expansion: integration, assimilation, conversion and Increase Control actions buffed; Tier 3 gets +1 seat.
- Integration Hotfix: integration speeds "slightly increased", annex base cost 75 (vanilla 200).
- Rubicon (Project Ultra): restores earlier values, no population share needed to accept a culture.
- Unlimited Integration (title only, [Steam](https://steamcommunity.com/workshop/filedetails/?id=3599897048)).

Defenders of the current pace:
- "Anything that slows the game down to keep the player from blobbing is awesome" (245, Reddit 1otah1m).
- "In 1340 integration takes forever, by the 1430s it's about 4 years" (351): speed shows improving bureaucracy.
- maddyjeanh, opellulo, Lord Canterbury (forum 1889381): slow by design, the game is 500 years.
- A PU in EU5 is a real union, not instant inheritance (393, Reddit 1p78d59).

## 6. Proximity

| # | Idea | Sources |
|---|---|---|
| PR1 | Cities, towns, forts, governors as local sources (anchors) | Reddit 1otlk8q (708, 463), 1pf41ye (1,642, 425, 390), 1xokk6n (120); forum 1870265, 1858673, 1752951; PR 29 F1/F2/F3/F4/F7/S1; mods Proximity and Control Improvements (town +20, city +30, megalopolis +80), Better Proximity (city 30, town 20, rural 10), Extended Control (castles give proximity), Better Proximity And Control (bailiffs in towns and cities) |
| PR2 | Softer decay: an S-curve, percentage loss, cap on proximity's share | Reddit 1xokk6n (GARGEAN, 58); mods that cut the land step from 40 to 15; PR 29 C1 |
| PR3 | Governor cap is arbitrary: soft cap or characters as governors | Reddit 1xokk6n (OP, 9__Erebus 37, situmaimesdemain 120); mods adding slots |
| PR4 | Terrain penalties too hard on mountain nations | Reddit 1xokk6n (74); PR 29 S1/F7; Paradox eased some in 1.1 |
| PR5 | Limit stackable proximity bonuses (Russia, Rome, Lutheranism) | Reddit 1p3r01x (1,928), 1peup68 (1,775), 1pamixq (1,869), 1qz16lf (1,091), 1tdrrdw (1,072) |

- Local anchors, the main design sentence: "cities themselves (or even better, forts/castles tied to funding and
  noble estates) should provide control... it's insane to think governments didn't have multiple locations
  across an empire" (708). "Cities do boost control, but don't act as a proximity source which is weird" (56,
  r/EU5 1pf41ye). Proposal tiers in forum 1870265 (Infinity_Machine): city size thresholds of roughly 50k, 100k,
  250k, 500k pops, largest cities giving 70 to 80 over a smaller radius than the capital.
- Mod values worth noting: Proximity and Control Improvements also lowers road and rail build cost (gravel 10
  to 5, paved 25 to 10, modern 50 to 25, railroad 100 to 50), land cost 40 to 15, port cost 40 to 20, river
  12 to 6, and adds +1 local and +2 naval governor slots.
- Better Proximity And Control moves the other way: its author found the northern European coast from Brittany to Denmark at 80 to 90
  control by the age of discovery, which "made me want to play in weird ways like spam cities on the coast and
  destroy every city inland".
- The favourites thread ([1xokk6n](https://www.reddit.com/r/EU5/comments/1xokk6n/), 957): proximity "creates
  a layer of abstraction that models the limitations of empires", rewards capital and governor placement, and
  gives naval versus land patterns. Top reply (628): "the best thing about the game".
- Why anchors are asked for: [r/EU5 1otlk8q](https://www.reddit.com/r/EU5/comments/1otlk8q/) (1,207):
  the build-cities-near-the-capital meta is "stale and ahistorical". Decent_Advance4944's answer:
  give towns and cities local proximity sources, not a proximity cost reduction.
- AI and anchors: Soter I (forum 1870265) worries the AI would not use a multi-capital mechanic and it would
  favour the player.
- [Multiple centers of control](https://www.reddit.com/r/EU5/comments/1pf41ye/) (1,326): top comment (1,642) wants
  it researched over ages ("keep the early game limited"); castles projecting control (390); fiefdoms as
  castle-based tags (425). Counter (83): bailiffs already do a soft version.

**Inference for England (not in any source).** No thread discusses England, Plymouth or Scotland. The wiki facts
give a plausible chain: every land step costs 40 proximity before roads, hills and forest cost -25% speed and
mountains -50% speed, and a crossing of sea or river adds separate costs. A location two or three steps from
London through hills or forest can fall to low control; this
is not proven for Plymouth or the Scottish border, and the mod's own `fao_weak_control_2` and 110-unit layer rule
may add to it. A check in game is the way to settle it.

## 7. The AI side ("Can the AI use it?")

- [Why did Paradox make AI conquer desire depend on distance, not proximity](https://www.reddit.com/r/EU5/comments/1vi14yi/)
  (1,158): "you have created a system that calculates realistic travel time from the capital... and you didn't
  combine them". Top replies: "You will have circle empires and you will like it" (912), and that proximity
  calculation per candidate province may be too expensive (244).
- [Something has always been disappointing me](https://www.reddit.com/r/EU5/comments/1y1y3xc/) (2,106):
  the AI ignores the incentives proximity creates and does not reunite lands (834); "Buy location" never
  works for the AI at any price (523).
- [Could the AI be discouraged from taking dumb land](https://www.reddit.com/r/EU5/comments/1osedgu/) (1,915):
  enclaves at 0 control for 50 years.
- Paradox forum posters on 1.5 ask for harsher overextension for the AI to curb border-gore (Marcelohss13032000).
- **Inference:** any mod change to control or cores applies to the AI as well. A rule the AI cannot respond to
  (for example a player-only governor choice) leaves the AI at the old behaviour.

## 8. Counter-arguments to remember

- Blobbing: easier control "would push players to blob non-stop like in EU4" (PR 29, F7/F3). Strongest on
  Reddit: the Russia nerf (1,700 upvotes of approval), "absolute control everywhere just does not seem
  plausible" (337).
- Realism: Babel_Triumphant (207): Russia did not reach its far reaches until the railroad.
- Control is working for compact states: "What do you mean by 100 control everywhere?" (1,633) is a joke thread
  about a small Rhineland state, with top replies (1,157 and 1,122) saying that is simply a small developed
  nation. A control fix that favours compact, high-urban states is what the system already does.
- Estates vs control: forum 1929521 page 6 shows long debates on what control means (tax evasion, land control,
  or following orders); no consensus.

## 9. Counts: ideas ranked by number of sources in this research

| Rank | Idea | Sources (this doc + PR 29) |
|---|---|---|
| 1 | Local anchors for proximity (PR1) | about 12 threads plus 4 mods |
| 2 | Integration too slow (IN1) | about 9 threads plus 5 mods |
| 3 | Core step weakens or goes (CO1, CO2) | about 7 discussion sources plus 5 mods |
| 4 | Release-and-annex exploit and its cure (IN3) | 6 |
| 5 | Softer distance decay (PR2) | about 5 plus mods |
| 6 | Make integration passive (IN2) | 3 plus Paradox's own 1.5 |
| 7 | Satisfaction as control source (K6) | 5 |

## 10. Notes for the design thread (inference, not decisions)

- Timing: Paradox's passive integration and stable cores arrive around spring 2027 and will make a 1.4.9 rework
  of the same area partly redundant. Decision for Matthew: how far to follow Paradox's own direction.
- Matthew's "remove cores" lean fits the mod-side evidence if it means removing the control gate, not the flag
  (section 3).
- "Fix low control after conquest" has three levers in the sources: raise the Conquered/Integrated values,
  speed integration with control, and anchor proximity locally. Only the first two are plain modifier changes
  (`local_max_control` and the integration speed modifiers, see VANILLA_CONTROL_FINDINGS.md); local anchors
  would need building or location-rank data.

## 11. Sources

Reddit (r/EU5, base `https://www.reddit.com/r/EU5/comments/<id>/`): 1y1y3xc, 1p3r01x, 1peup68, 1pamixq, 1p1jy4m,
1pf41ye, 1otlk8q, 1vi14yi, 1otah1m, 1p78d59, 1p0wix2, 1p2w46s, 1osedgu, 1ovrlsp, 1xokk6n, 1qz16lf, 1tdrrdw, 1tibmlt.
Paradox forum: [Tinto Talks #134](https://forum.paradoxplaza.com/forum/developer-diary/tinto-talks-134-integration-and-coring.1952826/),
[One change to control (M&T)](https://forum.paradoxplaza.com/forum/threads/one-change-to-control-system-that-would-make-it-so-much-better-from-m-t.1870265/),
[The issue with integration](https://forum.paradoxplaza.com/forum/threads/the-issue-with-integration-and-as-a-result-the-need-for-subjects.1889381/),
[Cities and towns as source of control](https://forum.paradoxplaza.com/forum/threads/cities-and-towns-as-source-of-control-and-proximity.1858673/),
[Control is the biggest issue, page 6](https://forum.paradoxplaza.com/forum/threads/control-is-the-biggest-issue-eu5-has.1929521/page-6),
[Regional capitals](https://admin-forum.paradoxplaza.com/forum/threads/regional-capitals.1752951).
Steam: [culture cooldown thread](https://steamcommunity.com/app/3450310/discussions/0/841753627754368580/),
[endless revolts](https://steamcommunity.com/app/3450310/discussions/0/572679917415898839/).
Mods (read through the Skymods and top-mods mirrors of the Workshop pages): Proximity and Control Improvements,
Better Integrated Locations, Autonomous Integration, 1.3.x Integration Hotfix, Extended Control, Better Proximity,
Better Proximity And Control, 1.4 Faster Expansion, Project Ultra: Rubicon (formerly Make EU5 Fun Again),
Cores/control/satisfaction rework (Hatsefiets). Wiki: Control, Integration, Patch 1.1 to 1.4.
Articles: [vortexgaming core proposal](https://vortexgaming.io/en/postdetail/950856),
[vortexgaming control changes](https://vortexgaming.io/en/postdetail/659658),
[roadmap](https://vortexgaming.io/en/postdetail/1283008).
