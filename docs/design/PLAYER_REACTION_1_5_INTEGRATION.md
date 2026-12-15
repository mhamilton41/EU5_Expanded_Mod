# Player reaction to Paradox's 1.5 integration and coring plan (Tinto Talks #134)

Status: research only (15 Dec 2026). Nothing built, no script read or changed. Follow-up to
[PLAYER_FEEDBACK_DEEP_RESEARCH.md](PLAYER_FEEDBACK_DEEP_RESEARCH.md) (PR 35) and
[PLAYER_WISHES_INTEGRATION_CONTROL.md](PLAYER_WISHES_INTEGRATION_CONTROL.md) (PR 29). Neither is replaced.
Feeds [CONTROL_REWORK_0_8.md](CONTROL_REWORK_0_8.md).

## 0. How to read this

- **Players** = what people wrote. **Paradox** = what the developers said. **Inference** = my reading, marked as such.
- Counts are posters or threads, never votes, unless a number is called "upvotes". I tallied stances by hand from page
  summaries; treat them as "about", not exact.
- What I could and could not read (stated plainly):
  - **Paradox forum thread** ([Tinto Talks #134](https://forum.paradoxplaza.com/forum/developer-diary/tinto-talks-134-integration-and-coring.1952826/),
    16 pages, 304 posts, 2 to about 14 Dec 2026). The fetch tool cuts each page near 100,000 of 120,000 characters, so I read about
    the first 13 of 20 posts on each page (pages 2 to 15, plus the tail of pages 3 and 9, and all of 16). Roughly 200 of the 304 posts.
    Page 1 was read only in part (posts 1 to 14).
  - **Reddit** has far fewer posts about this than the forum. The diary thread on r/EU5
    ([1yazddb](https://www.reddit.com/r/EU5/comments/1yazddb/), 383 upvotes, 293 comments) I read about 27 top-level
    comments of (the top ones and one more page). The rest were not read. Reddit search is poor, so other threads
    were found by title, then read for the words integrat, core, control, proximity, overext, cabinet.
  - Page text came through a summarising fetch tool. Quotes are as reported by it; I did not verify them against
    the page source.
  - Steam's copy of the diary has no comments. I found no later Tinto Talks (#135 or later) and no Paradox
    follow-up on integration (section 4).

## 1. Answer first

1. **Matthew is right that the reaction is negative, but the target is narrower than "the 1.5 changes".** On the
   forum I count about 50 posters objecting to something and about 25 supporting the package, so roughly 2 to 1
   against. Reddit is milder: the top reply to the diary (422 upvotes) is "Overextension coming back, but tied to
   unintegrated wealth instead of a flat number, sounds like the EU4 version done properly. Cautiously hyped!"
2. **What is disliked, in order:** Overextension (about 35 posters). The times: 25 to 29, 55 and close to 100 years
   (about 20 posters, plus the 198-upvote Reddit comment on them). That control, core, culture and religion feed each
   other in a circle, so the slow start stays slow (about 8). That the cabinet is still needed (about 8). That the
   core flag exists at all (about 10, plus a 397-upvote Reddit thread).
3. **What is liked:** integration and coring running by themselves, and the freed cabinet slot (about 15 posters).
   Culture, religion and control setting the speed (about 8). Stable cores that are not lost when the culture share
   moves (a few).
4. **Paradox has not answered.** The only staff post in 304 is the diary. It says overextension is "currently under
   review and testing internally" and "could easily cross the line into punishing the player". Posters notice
   ("Still zero reaction from the devs ?", Koba135, page 12 of the forum thread).
5. **Proximity is almost absent from this reaction** (about 7 passing mentions). The anchors, governors and
   distance ideas in the earlier docs come from other threads, not from the 1.5 diary.
6. **The mood is not only about integration.** In the same weeks the community was angry about Paradox's use of
   AI-written text (Reddit "Johan's Comments", 1,658 upvotes, 1,238 comments; PC Gamer, 9 Dec 2026). The same subreddit's
   top posts also include "EU5 is not on game awards" and "This sums up why I never truly enjoy EU5" (868). So some
   forum anger ("FIx your games", "no one wanted them") is general, not about integration.

## 2. What Paradox proposed (recap, from PR 35)

Two passive monthly bars (Conquered to Integrated, Integrated to Core), speed from culture, religion and control,
about 0.55 and 0.6 per month at best. Cabinet action only +33% on integration. Cores stable once earned.
New Overextension from unintegrated wealth: full means integration 50% slower, coring stopped, cabinet efficiency
and influence halved. Times quoted by Paradox: 25 to 29 years for same culture and religion, about 55 years to
integrate and close to 100 to core for neither. All "a dev build, numbers may change".

## 3. What players said

### 3.1 Overextension (the main target)

| Objection | Who said it | Quote or detail |
|---|---|---|
| Pure punishment, no lever | One Proud Bavarian, Nerexa, Papulatus, Grimster69, Mewnine, Zhelva, Gravelord Nito, Edwin_S, Valkanna, TeK4 | "a punishment mechanic by every part of its design because it misses any lever to actually counteract it". TeK4 says they will stay on 1.4 |
| Copy of EU4, "gamey", shallow | Álvaro Núñez de Lara, Clark, Sir_Niclas, sGoblino, Lord Lambert; Reddit Miserable_Victory450 | "a weird relic from eu4 instead of using the tools eu5 already has" (Reddit); "as deep as a puddle" (sGoblino) |
| Duplicates control, court cost, antagonism | TripleAgent, FleetingRain, MarshalWoody, Sanasaki, ryvoin, Chieron | "Why can you not just use existing metrics already in the game (Stability, Legitimacy, Control...)?" |
| Wealth base rewards wrecking buildings | SinTeo, SgtStiff; Reddit Little_Elia (24), dyrin (29) | "This seems to incentivise closing/destroying buildings/rgos in the conquered territory" |
| Hits small and fast-growing states | Nova86_05, Srokid, Kotyk-durkotyk, Sniggles, MrMess85, CrabHelmet, ImperialGuardian; Reddit Belaire, kraapa | "It penalises expansion for minors and encourages expansion for big blobs" |

**Defenders (about 8):** ImperatorDecens (exceptions would create a vassal-swarm meta), Palfouri, 1stTemplar,
torpedo8878, onodera, Bernicvs (with conditions), Gotham ("Trust the devs", answered by "Do they?" and "Decisions
one just told us they do not know"), Reddit karl_mainz (422) and jmorais00 (18, EU4's was also a soft cap tied to
development). Their argument is the usual one: expansion should be slowed and made expensive.

**Alternatives to Overextension** (each from one or two posters, none dominant):
- A free threshold, with modifiers from traits or advances (RTK10; Chieron for minors).
- Positive effects too, such as lower court or bureaucracy costs (John-Talbot).
- Tie it to war and occupation, not wealth (SinTeo). Let the integration action cancel it (PuppyMan2).
- Ruler skill, or a visible tracker with diplomatic effects only (Sir_Niclas, Chieron).
- Drop it and use control, court cost and satisfaction (TripleAgent, FleetingRain, ryvoin, Sanasaki).

### 3.2 The times and the circle

- 198 upvotes, Reddit DropDeadGaming, quoting the diary's numbers: "jesus fucking christ". 60 upvotes, Geraltpoonslayer:
  55 years is "way too high".
- Numbers players name instead: integration 10 to 20 years (nicu_nub123), coring same-culture land 15 years at most
  (WeebooSlayer420), 30 to 60 years total instead of 100 to 150 (StefanOyx), "cut in half" (Reddit EtienneDx, who
  plays slow games and fears ending up with a quarter of the land), 20% off (Valkanna), "100 years does not seem fun" (Konigi).
- Defence of the times (about 4): Chieron (55 years is about EU3's coring timer), Aule_the_creator ("a lot of the anxiety
  ... come from reading comprehension": about 15 years to integrate and 14 to core), Daamned (not slot-limited, so the
  whole world could be integrated in about 55 years), 1stTemplar (25 to 29 is the whole ladder).
- The circle: "In order to get control you want core and to get core fast you need culture and religion" (RuralDragon);
  Reddit corvosfighter (80): Conquered and Integrated still cut max control and assimilation, "continuing the existing stupid
  negative feedback loop"; Blitcut (Reddit) and Blackcat321: slower coring means the control from it should be buffed.
  Syrman: "main problem of non-integrated provinces was lack of control".
- Conquered land: PDXEv says conquered should be 0 control, not negative. NamelessOne- reminds that gaining control to
  100% on captured land already takes 3 to 10 years. Reddit albacore_futures (151): full court cost for a
  conquered province that gives nothing is "very dumb".

### 3.3 Cores themselves (closest to Matthew's "remove cores")

- **Reddit "Why have Cores at all?"** ([1ybzlfk](https://www.reddit.com/r/EU5/comments/1ybzlfk/), 397 upvotes, 91.8%
  upvoted, posted 3 Dec, the day after the diary). The OP says cores are "an arbitrary magic modifier" and proposes that
  control come from proximity, tolerance, satisfaction and local crown power, with a negative modifier on newly
  conquered land in place of coring. Top replies: GARGEAN (292) "a lot of systems that seemingly step on each other";
  Marshal_Rohr (216) points to "a Chinese dude" who proposed letting conversion, assimilation and control improve at
  their own rate and dropping coring (probably the r/EU5 1tibmlt essay I could not read earlier; **inference**);
  Salvinuss (83) keeps integration as a "recently conquered" idea; FrostPegasus (55) "De jure"; Poro_the_CV (31)
  "what Imperator Rome does"; narutoncio (20) cores as the political core that deters others, and high control
  should make cores, "not the other way around".
- On the diary thread: lGSMl (56) "EU5 already does it without cores - thats what the whole control mechanic is about",
  CK3 de jure and de facto instead; H4FJ (49) "Control already is a thing"; NotSameStone (20) asks what a core even
  represents. On the forum: ryvoin, Sleelan (a decaying Separatism modifier tied to Control), Sanasaki, TripleAgent.
- Counter (few): ArchangelGabriel defends majority-culture cores; LaroonDynasty (3) likes the sense of a "border claim of
  antiquity"; JoeCensored (7) wants some way to mark core territory versus colonial land.
- **The part players want kept is the claim.** Reddit Bigpetewithdamete (379) "Cores should give you a perma CB,
  it's absurd that you have to find a justification for war against a country that already illegally holds your core
  territories". Also peteoj and We Who Are About 2 Die (forum, permanent casus belli), Togelic (what happens to cores
  when someone else conquers them, a return-core war goal), Reddit TheChasm2 (return cores will be "CRUCIAL").
  **Inference:** this matches the 0.8 D4 decision (remove the core status, keep claims).
- **The exploit worry:** accept a culture, core, then drop acceptance (Reddit Wolfish_Jew 63, Lucina18 7; forum Hatsefiets,
  RellMayers, Kielak). Reddit klngarthur (17) works out that dropping acceptance may even lower rebel progress.
- **Only primary and accepted pops grow in cores:** asked to be removed by Kotyk-durkotyk, Dogukan91, HypnoSkales,
  PortDoubloon01, onodera ("Only Primary and Accepted Promotion makes sense, but growth?"). Also from PR 35.

### 3.4 Other design proposals

- **Gradual instead of binary:** Elelarion, Kaiser Dolf II (penalties scale with progress), artvs_vltra (core bonuses ramp
  0 to 100%), viron1997 (one country-wide integration percentage), Xaviour, Reddit MinMaus.
- **Religion drives integration, culture drives cores:** We Who Are About 2 Die, YourPalLags, Denba, PartizaniTetovar.
  Religious tolerance should count (Reddit ferevon asks; martijnlv40 says the tooltips say it does not).
- **Pops and satisfaction:** pipn123, Hatsefiets, onodera (estate-power-weighted pops), aantia, Sanasaki, MacbethTheKind
  (accepted culture as a legal status, "not a magic coring spell").
- **Neighbour-first spread:** Reddit EtienneDx ("neighbor locations should get an integration/coring bonus"); the
  Autonomous Integration mod in PR 35 works that way.
- **Local government:** Lucina18 (Reddit): "actual local administration for all of this" and composite monarchies as one
  tag. Yongmay: governors as in Imperator. NeveHanter: more proximity sources.
- **Proximity inside this thread (all of it):** NeveHanter (governors, court locations, capitals); Rule Britannia (land
  next to France should be harder to integrate); eddin2 (tie integration to proximity); SinTeo (proximity for governors and
  islands); Oglesby (proximity and accepted culture help small nations); Uloncl (AI expansion will follow proximity);
  Reddit ImmediateAd4312 (6) "Governors and sources of proximity". Nobody argues local anchors as a fix here.
- **Cabinet:** Magj101, bombbaykids!998 (coring takes about four actions, integration one: "to play optimal ... I have to
  use 4"), xur, Lord Lambert (the cabinet incentive remains) against foreverf117, alexgmcm, kirillkuts, Daamned (integration
  is not slot-limited) for. Reddit NetStaIker (116) and drallcom3 (54): the cabinet "is really just mana in disguise".
- **Reddit side threads** (about 150 comments across three): 1ygaur4 (566 upvotes), drallcom3 (50): the game "is tedious
  once you have more than 10 locations"; DrunkAtren (34): "tired of war and coring process after it". 1ybuyzz (104):
  ToasterStrudles says integrating locations is "much too easy" and control should be harder far away, the opposite
  of most voices. 1yc6k7h (10): MinMaus and Miserable_Victory450 on binary coring and Overextension.

## 4. Did Paradox respond?

- **No staff reply in the forum thread.** Every staff post is the opening diary. Koba135 (page 12): "Still zero reaction
  from the devs ?". anto5544 (page 9) also notes it. Some posters quote "PDX Habi" for diary lines; those lines are the
  diary's own.
- The diary itself says overextension is under review and that Paradox "see[s] this as a feature that could easily cross
  the line into punishing the player". The system is "mostly complete" but numbers may change. The diary also says
  "Stalling via maxed out overextension on its own is not possible" (macluk80 asked what that means; Nerexa answered
  that integration just drops to 0 and you can ditch land as vassals; no staff answer).
- The r/EU5 copy was posted by PDX_Habi; I saw no staff comments in the part I read.
- **Dec 14:** a "Happy Holidays from Paradox Tinto" post and a letter from Johan Andersson say nothing about 1.5 or
  integration. It announces a joke "Holiday branch".
- **Roadmap dates differ by source.** The May 2026 roadmap (gry-online, gamewatcher) names 1.5 "Orleans" for early or
  winter 2027 with the "Auld Alliance" pack (France, Scotland, Hundred Years' War). PR 35's source says about May 2027.
  Neither source says integration is part of 1.5; the diary does. **Inference:** a Paradox Hundred Years' War pack in
  the same release as new integration rules overlaps the mod's own French and English work. Worth a check when 1.5 ships.
- Johan Andersson's earlier statement (gry-online, May 2026): the team "didn't fully anticipate how loudly and helpfully
  the community would point out gaps in the design". No sign of that yet on this diary.

## 5. Strongest alternative designs by support

No design has a clear majority. In descending reach:

| Design | Support | Comment |
|---|---|---|
| Remove coring, let control, assimilation, conversion improve at their own rate; "recently conquered" malus | Reddit 1ybzlfk (397), GARGEAN 292, Marshal_Rohr 216, lGSMl 56, H4FJ 49; forum ryvoin, Sleelan, Sanasaki | Closest to Matthew's lean |
| Keep a claim: cores or claims give a permanent casus belli | Reddit 379; forum peteoj, We Who Are About 2 Die, Togelic | Strongest single thing players want kept |
| Shorter times, faster for same culture and religion | Reddit 198, 60; forum about 10 | Consistent with "not 100 years" |
| Drop or redesign Overextension using existing metrics | about 35 forum posters | |
| Imperator-style governors or rights instead of cores | Reddit Poro_the_CV 31; forum 30KFanatic, Yongmay | A few |
| Gradual or percentage instead of binary | about 8 | |

## 6. Where this changes the earlier conclusion

The earlier docs (PR 35 sections 1 and 10) say Paradox's 1.5 direction answers Matthew's "no cabinet" complaint, and that
the decision is how far to follow it. After this research:

1. **Follow the passive, off-cabinet part.** It is liked or accepted by most who commented on it, and it matches Matthew's
   wish. The objections to it are about speed and the circular control gate, not the idea.
2. **Do not copy Overextension.** About 35 posters object, Paradox itself calls it under review, and the main alternative
   is "use control, court cost and satisfaction". The mod already has control and cost effects to build on.
3. **Do not copy Paradox's times.** Players ask for much shorter (10 to 20 years to integrate, 30 to 60 in total). Matthew's
   "not 100 years" is the majority view in this sample, not a minority one.
4. **The earlier worry "a 1.4.9 rework will be overtaken in 2027" is stronger, not weaker.** Paradox's numbers and
   Overextension may change before 1.5 ships, and the Auld Alliance pack may overlap the mod. Any rework should be
   small, in neutral files, and easy to remove.
5. **Matthew's D4 (remove core status, keep claims) now has direct support** from the 397-upvote thread and the 379-upvote
   claim comment. Nobody I read argues for removing claims; nobody argues for keeping the +20% control from the core
   status, except as a reason cores matter.
6. **Proximity is not part of this debate.** Treat the local-anchor ideas (PR 35 section 6) as a separate, more
   upvoted request that this research neither supports nor weakens.
7. **Revised caveat for "players hate it":** forum anger is partly general (AI-text controversy, DLC reviews, "Fix your
   games"), and Reddit's top comment was favourable. The firm findings are Overextension, the times and the circle.

## 7. Limits and next steps (inference)

- About 100 posts were unread and most Reddit comments were not read. A second pass could read the rest of the forum
  pages with offset 100000 and the Reddit comment cursors, if a firmer count is wanted.
- Beta feedback for 1.5, if Paradox opens one, would be the next real signal. I found none yet.

## 8. Sources

Forum: [Tinto Talks #134](https://forum.paradoxplaza.com/forum/developer-diary/tinto-talks-134-integration-and-coring.1952826/)
(pages 1 to 16; staff: PDX Ryagi). Steam news copy of the diary:
[store.steampowered.com/news/app/3450310/view/716797536413679711](https://store.steampowered.com/news/app/3450310/view/716797536413679711).
Reddit (r/EU5, base `https://www.reddit.com/r/EU5/comments/<id>/`): 1yazddb (diary), 1ybzlfk (Why have cores), 1yc6k7h, 1ygaur4,
1ybuyzz (side threads), 1yg5dup and 1yktrkl (context, AI controversy and holiday post), 1ygzkid (title only).
News: [PC Gamer, 9 Dec 2026](https://www.pcgamer.com/games/strategy/europa-universalis-5s-game-director-says-hes-trying-to-save-jobs-with-ai-as-more-paradox-devs-defend-using-claude-dont-f-cking-call-this-corporate-greed/),
[gry-online roadmap](https://www.gry-online.pl/newsroom/europa-universalis-5-zmieni-sie-nie-do-poznania-paradox-w-koncu-p/zf30c5d),
[gamewatcher roadmap](https://www.gamewatcher.com/news/europa-universalis-5-2026-roadmap),
[purepc, Fate of the Phoenix reviews](https://www.purepc.pl/europa-universalis-v-fate-of-the-phoenix-negatywne-oceny-aktualizacja).
Source counts: 1 forum thread (about 200 of 304 posts, about 100 distinct posters), 7 Reddit threads (one read in part),
1 Steam news page, 4 news articles.
