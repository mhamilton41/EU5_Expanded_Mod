# Two community posts on integration and coring, and how they fit the 0.8 decisions

Status: notes only (25 Dec 2026). Docs only. Nothing built, no script read or changed, no earlier decision changed.
Source: two texts Matthew pasted into the project chat. Follow-up to
[PLAYER_REACTION_1_5_INTEGRATION.md](PLAYER_REACTION_1_5_INTEGRATION.md). Feeds
[CONTROL_REWORK_0_8.md](CONTROL_REWORK_0_8.md) (D4) and [CONTROL_EFFECTS_0_8_D3.md](CONTROL_EFFECTS_0_8_D3.md) (D3).

## 0. Where the texts come from

- **Text 1** is a Reddit post reacting to Tinto Talks #134 (Integration and Coring, 2 Dec 2026). The pasted copy does not
  name its author, so none is credited here. It is a critique of Paradox's 1.5 plan and a counter-proposal.
- **Text 2** is an essay about EU5 as a whole. It was written by @伊利汗国完者都 on Zhihu
  (original: https://www.zhihu.com/question/2035732805708144969/answer/2038682460989412411) and translated into English by
  Reddit user u/TCF518, who says machine translation was used to help and that the original author's opinions do not fully
  match theirs. Whoever reposted it in the pasted copy adds that they agree with all of it. The translator omitted two
  sentences of impolite criticism and added notes in brackets, plus supplements from the original's comments in braces.
  Where this document says "the essay says", it means that translation, not the Chinese original, which I did not read.
- Both are opinions from players. Neither is a Paradox statement, and neither has been checked against the game files.
  Where I compare them with the mod, the mod side comes from our own docs. Nothing here was read from the vanilla files again.

## 1. Text 1: the Reddit critique of Tinto Talks #134

### 1.1 What the post argues about Paradox's plan

The post says Paradox's approach reaches none of its own goals and is a worse system overall. The 1.5 plan, as the post
describes it:

- Conquered land moves to integrated by itself each month, without a cabinet member.
- A core is no longer lost when the location falls below the culture majority threshold. A core stays a core.
- The cabinet action becomes an accelerator for step 1 instead of the main monthly progress.

Its objections:

1. **Still ternary, with binary transitions.** Conquered, then integrated (step 1), then cored (step 2). A conquered province
   gives the same penalties at 1% progress as at 99%. An integrated province gives the same penalties however close it is to
   becoming a core.
2. **The cabinet action is still pseudo mandatory.** Cabinet members are now a percentage accelerator, and flat progress from
   religion and culture is added on top. So a cabinet member is most efficient in locations where the flat modifiers add up
   highest, which means all available slots go to locations that qualify. In locations where the action is not worth it, the
   plan encourages handing the land to a subject. With the proposed Overextension, which would slow the integration of the
   land you actually want, the cabinet is used on every slot and the rest goes to subjects.
3. **Overextension is a new system forced in to do badly what existing systems do better.** The existing systems can already
   discourage mindless blobbing, and Overextension works against another of the team's goals.

### 1.2 The counter-proposal

The post's line is to stop clinging to old EU4 systems. Delete the conquered, integrated and cored states, and use control,
monthly control gain and proximity, which are modern EU5 systems. It says "feel free to suggest your own", so the numbered
design below is an example and not a fixed plan.

1. **Fresh conquests start at 0 control.**
2. **Max control of a fresh conquest** comes from:
   - proximity to the capital or the nearest local governor;
   - the ratio of state religion pops to other pops, where the weights depend on the societal values (a deeply Humanist
     country takes less of a penalty from other religions, a deeply Spiritual one weighs its own faith pops more). To avoid
     modifier stacking, the post would tie the weights directly to the percentage of the value instead of using the
     Tolerance of True Faith, Heretics and Heathens modifiers;
   - the ratio of primary and accepted culture pops to others, weighted the same way, with the weights complementing the
     religion ones;
   - any other max control source, such as Bailiffs.
3. **Monthly control gain is the integration.** Newly conquered land is rebellious and has separatism, so separatism should
   cut the monthly gain, down to little or none or even negative while separatism is high. Separatism itself should move:
   - a high Serfdom value makes a stationed army better at reducing separatism through the existing suppress rebels action,
     which gives professional armies a historical use;
   - a high Free Subjects value gives a slower, global, gradual decline of separatism in fresh conquests ("if the new
     overlord is more chill than the last there is not that much reason to not integrate into that state").
4. **The cabinet action.** The integration action becomes unnecessary, because the max control and monthly control gain action
   already exists. It now stands for the crown prioritising a location. The post suggests tying it to the estate of the
   character used: a powerful noble working on newly conquered land while the nobility is much stronger than the crown could
   force concessions (for example an estate building built on the crown's behalf there), while a crown character would not.
   That makes the choice between a skilled noble who is faster but costs concessions, and a weaker crown character who is
   slower but safe, depending on whether the crown can afford more estate power.

### 1.3 Anti-blob argument

Blobbing is already discouraged: slider expenses scale with total wealth and antagonism. The post says rapid expansion is
mostly an economic issue and not an integration issue, and that a very rich country does not feel the slider costs. It
closes by asking Paradox to use the simulation tools it built and to look at the old EU4 systems again, since most can be
modelled with existing game systems. Interconnecting integration, societal values, rebels, separatism and estates would
reach the team's goals without adding Overextension.

## 2. Text 2: the Zhihu essay (translated by u/TCF518)

### 2.1 Thesis

- EU5 should not try to break up more empires. It needs to create more of them. The goal should be to simulate the rise of
  a great power as well as the decline, and a minor power should be able to become a great power so the list of great powers
  is not the same from start to finish.
- EU5 does not have too few mechanics but too many meaningless ones. The fix is deleting, not adding.
- The game carries technical debt from EU4, and often an EU4 mechanic and an original EU5 one overlap and conflict.

### 2.2 The eight points

**1. Proximity, control and prosperity overlap with the core system.** Conquered land already has slowly growing control and
needs time to recover prosperity, so the essay asks what integration and cores are for. Delete the concepts of core,
integrated and unintegrated, and use only the proximity-control-prosperity system. The cabinet action for integrating then
goes too, since the actions for control and prosperity already exist. The essay calls the core system "pure poison left over
from EU4".
- Examples: Uzun Hasan moved his capital to Tabriz at once after conquering it, and nobody told him to wait twenty years.
  Zhu Yuanzhang's conquest of Zhang Shicheng (Wu in game) was fast and easy without "cores" on the whole country.
  Russia took the Neva region from Sweden and moved the capital there almost at once, founding Petrograd. The essay says
  Russia drained the region's labour, grain and materials within a year or two, so control there was clearly not low, and
  the returns exceeded most older Russian land.
- Long list of fast rises the game blocks: Ottomans, Lithuania, Muscovy, Burgundy, Napoleonic France, Timur, Qara Qoyunlu,
  Aq Qoyunlu, Safavids, Afsharids, Oman, Uzbeks, Kazakhs, Dzungars, Mughals, Sur, the East India Company, Ming, Oirat, Shun,
  Qing, Oda, Tokugawa, Toungoo, Majapahit, the Inca, Mali and Songhai.
- Expansion becomes hard only when the state is huge and the frontier stretches past effective reach (Ming and distant
  Vietnam).
- Pre-national loyalty: people identified with the state they lived in. Parisians rose against English rule while Gascony
  stayed obedient, because Gascony was tied to England through its duchy. The Dutch revolted against Spain while Catalonia
  stayed Spanish because it was within Madrid's reach. The American colonies left over distance and economics, not because
  they lost a core.
- The core and integration states are a three-way logic (unintegrated, integrated, cored) that clashes with the smooth
  proximity-control scale.
- Aside: the essay mentions a mod that integrates provinces automatically, with speed bonuses from nearby cores, integrated
  land and proximity. The author likes it but would still delete cores, keeping them for diplomacy only.
- Comments in braces: several argued to keep the core idea in diplomacy and politics by turning cores into claims, with
  possible cultural claims from late-game technology, and one suggested a cultural multiplier on proximity-control.

**2. The food system overlaps with the goods system.** Food is a byproduct of wheat, rice and other edible goods, but
armies and people consume "food" and not the goods. Absurd results follow: a region has cheap food but expensive wheat and
rice because it has yeomen and no large farms, and another has cheap wheat and rice but starves because an army ate the
"food". Little in game explains it. Tribesmen do not even produce food. The essay suggests deleting food, using the actual
crops, with granaries storing those, and allowing two products per province (a rice and fish province like Ningbo, or wheat
and silver at Kuttenberg).

**3. Accepted culture overlaps with cultural opinion.** "Accept culture" is an EU4 idea with no historical parallel (the
Russian court spoke French and never accepted French culture). Related cultures simply get along: Novgorodian and Muscovite,
or Jianghuai, Wu, Zhongyuan, Gan and Chu. Replace accepted culture with cultural opinion, culture group and language family,
so a culture that likes the primary one and shares its group gets core-like benefits automatically, and delete "cultural
capacity". Otherwise Ming (Jianghuai) can click "accept Japanese culture" after conquering Japan while Chaozhou, which is
Han, cannot be accepted because its population share is low.
- Do not apply modern nationalism to the past. Commoners rebelled over how they were treated, not over the ruler's language,
  and accepted Di, Xianbei, Shatuo and Jurchen rule when life was decent. Strong ethnic feeling needed pre-existing hatred, or
  nobles, scholars and burghers, or high literacy. Examples: Mongol massacres explain resistance to a second Ilkhanate,
  while an alternate Ming arriving in the Middle East would be met with curiosity. Byzantine Greeks distrusted Latins after
  1204 but would have looked at Armenians, Georgians or Muscovites with far less hostility (Zeno the Isaurian as precedent).
- The essay's conclusion is that culture carries far too much weight in EU5 and religion far too little. A Greek who became a
  Muslim in the Ottoman Empire had nearly full rights, while a Turk who became Catholic would be executed. A brace note asks
  where EU4's "convert before assimilate" went.

**4. Population capacity overlaps with the food system.** Capacity exists on top of food supply, so a location with a full
granary, no plague and good order can still be capped (the essay's example is Hovd, nearly half the size of Hainan island,
capped at 40,000). Irrigation and climate raise both food and capacity, which counts twice. The essay would delete
capacity. If the Little Ice Age causes starvation, that is realistic and makes the late game harder as players say they want.

**5. War score limits overlap with the other expansion limits.** Coalitions, manpower, war exhaustion, low control, rebels,
stability cost and claim costs already limit expansion, so the cap of roughly 100 war score per war is artificial. The essay
would remove it. Napoleon, Timur, the Ottomans, Ming, Qing, Mughals and Safavids took huge amounts in single wars.

**6. Bridges and roads overlap.** A bridge makes crossing a river 5% faster than flat land without a river, which is odd
since a bridge in the wilderness would not beat open ground. Bridges should be part of the road network. The essay calls
this minor.

**7. Vassals overlap with international organisations.** Paradox already replaced personal unions with an organisation and
the Tatar Yoke replaces the Rus vassal system, so most vassals, perhaps all, could become organisations. Tributaries become
"Tianxia" style organisations, several of which could coexist (Ming, Northern Yuan and Qing did; Vietnam and Japan each ran a
small one). Byzantine pronoias, the Ottoman provincial system, French fiefs and Venetian trade vassals could be
organisations with laws, and a country would belong to several, as suzerain in one and vassal in another. Vassal war
autonomy could be a law, with the suzerain letting a frontier vassal fight and either staying out or joining depending on how
it goes. French feudal fiefs and the Polish noble republic differ little from the HRE as an organisation, apart from France
having "reformed itself" successfully. When Austria inherits Bohemia, it would simply take Bohemia's seat as suzerain in
the existing feudal organisation, with its laws and agendas kept.

**8. Farming, forest and fishing villages contradict themselves.** A "farming village" building does not hold peasants who
farm. The essay's example has 1,001 peasants and one village for 1,000, where only one peasant works the fields while the
other thousand sit in the village giving him bonuses. Villages should form on their own where yeomen or fishermen live, the
way burghers and soldiers find housing without a building. Keep market villages, which need organisation, plus mills, fish
ponds, docks, farms and cemeteries.

### 2.3 Conclusion of the essay

Stop inventing mechanics and streamline now, while the code is young, because the window closes once it is tangled. It would
improve gameplay, lower the learning curve, cost little and cut CPU load. If Paradox wants new content, add more situations
and special international organisations, which modders can write more easily than core mechanics and which keep the basics
stable. The author says they love Paradox games and do not want to see EU5 ruined.

## 3. How this fits what we already decided

Nothing below changes a decision. It sorts what already matches, what is new, and what the mod cannot take.

### 3.1 Already matches

| Idea in the posts | Where we already are |
|---|---|
| Remove the core status, keep the claim use (essay 1, comments in braces; text 1 drops the three states) | **D4** (CONTROL_REWORK_0_8, section 10): remove core status, keep claims renamed claim, HYW claims and conquest casus belli unchanged |
| Integration without a cabinet slot (text 1, essay 1) | **D3 decision 7**: integration runs by a monthly script pass and no cabinet action is needed, and the cabinet action stays as an optional accelerator |
| Fast rises: newly conquered land near the capital should work almost at once (Petrograd, Tabriz) | **D3 section 4 and 5**: conquest floor of +30% fading to +15%, and local anchors (integrated province capitals and fortified locations) |
| Integration in 8 to 20 years and not 100 (essay 1 says "over a decade" is too long) | **D3 section 3**: 8 / 12 / 16 / 20 years, Matthew's "not 100 years" |
| Do not copy Overextension; use control and cost systems instead (text 1) | **PLAYER_REACTION section 6 item 2** and D3 section 8: the mod has no Overextension, and distance, the floor and slower overseas integration do that job |
| Integrated land should get most of the control a core gets (essay 1 aside, the auto-integration mod) | **D3 decision 8**: integrated land gets core's numbers by overriding `integration.txt` and five gameplay files |
| Distance and proximity matter more than culture labels for control (essay 1, Gascony and Catalonia) | **D2 and D3 section 5**: layer 1 vs 2 stays on map distance, proximity and anchors stay in the design |

### 3.2 New in these posts, and different from our design

These are proposals for Matthew. None is adopted.

**P1. Replace the fixed bands with a continuous max-control rule (text 1, step 2).** Our D3 puts land into four bands by
culture and religion and ends integration on a timer, with the floor fading as it goes. Text 1 would drop the timer. Max
control would come from proximity plus the religion and culture ratios, and control would simply grow toward it. Effect
on the mod: closer to one smooth number, but it replaces the monthly script pass with something we would have to express
through modifiers on live triggers, and we have not measured whether the game can do that (the unknowns U1 to U8 in
CONTROL_EFFECTS_0_8_D3 are still open). Decision for Matthew: keep the four bands, or move toward a continuous rule.

**P2. Separatism drives monthly control gain (text 1, step 3).** Land with high separatism gains little or no control, and
separatism then falls over time. This ties integration to the rebel and separatism system that already exists. Under our D3
the band sets the pace regardless of separatism. A middle option would be to let separatism pause or slow the monthly pass.
That needs a read of how the vanilla separatism value and the rebel strength interact with control, which has not been done.

**P3. Societal values set the weights and the separatism decay (text 1, steps 2 and 3).** Humanist versus Spiritual would
weigh the religion ratio, Serfdom versus Free Subjects would change how well stationed armies suppress separatism and how
fast it fades. This is the part of the post that uses a system we have not touched. Our bands compare the owner's primary
and accepted cultures and religion only. Effect on the mod: it would give integration a link to the player's own
choices, but it needs the value names and effects read from vanilla, and it adds balance work.

**P4. Estate character trade-offs on the control action (text 1, step 4).** Using a noble, clergy or crown character for the
control cabinet action changes the speed and may cost concessions. Under D3 the cabinet is only an optional accelerator, so
this would give that accelerator a real decision. It would also touch the estate system, which the mod has not changed
before. This one is the largest and I would leave it for a later, separate design thread.

**P5. Cultural opinion and culture group replace accepted culture (essay 3).** Our D3 bands still use accepted culture,
because vanilla does. Replacing it with cultural opinion would affect far more than integration (accepted culture is
read in many places in vanilla script, which I have not counted), so it is a vanilla rewrite and sits outside 0.8. It is still useful as a test:
the essay's Ming and Japan example is a case our four bands would handle the same way as vanilla, which is a point
Matthew can weigh against the "obvious to the player" aim of 0.8.

**P6. Religion should weigh more than culture (essay 3).** This agrees with the weights text 1 puts on religion. Under D3
the case table already puts a foreign culture with the same religion and an accepted culture with another religion in the same 16 year band, so the two count the same. A light
adjustment would make a religion difference cost more than a culture difference. This is a number change only, and it
could go in with calibration (U1 to U8) without a design change.

### 3.3 Outside the scope of this mod right now

The essay's points 2, 4, 5, 6, 7 and 8 (food and goods, population capacity, the war score limit, bridges and roads,
vassals as organisations, villages) are not about integration or coring and are not in the 0.1 to 1.0 roadmap. Point 7 touches
vassals and subject types, which D5 and the allegiance work already deal with, but I have not checked how far. I list them only so they are not lost. If Matthew wants any of them as a workstream under
2.1 (fun content, to define), each needs its own scoped question, per CLAUDE.md. My guess (inference, not checked) is that the war score limit (point 5) is the closest to the 1836 workstream, since it
limits how fast a country can grow toward the 1836 map.

### 3.4 What the two posts add to the earlier research

- They are two more voices for the same direction as the 397-upvote Reddit thread and the 379-upvote claim comment in
  PLAYER_REACTION: delete the core status, keep claims. They do not change the count from that doc, which is a count of
  about 50 objecting forum posters.
- They add the idea that integration should be continuous and tied to separatism and societal values. In the earlier
  research, "gradual or percentage instead of binary" came from about 8 posters, so this is a known minority view with a
  more detailed design behind it now.
- They share the earlier caveat. Paradox may change the 1.5 numbers before release (May 2027 is the earlier estimate), so
  the more a design copies the exact 1.5 plan, the more likely it is to be overtaken. The mod's choice to avoid
  Overextension is the safer side.

## 4. Questions for Matthew

One scoped question at a time, per CLAUDE.md. None is blocking, since D3 and D4 stand.

1. Do you want P2 (separatism affecting the monthly pace) looked at as a read-only device step, as an add-on to the unknowns
   already in D3?
2. Should P6 (religion costs more than culture in the bands) go on the calibration list for step 2 of D3?
3. Should P1, P3 and P4 stay parked until the first integration build is tested, or should one of them become its own
   design thread now?

## 5. Sources

- Text 1: Reddit post reacting to Tinto Talks #134, author not named in the pasted copy. Pasted by Matthew, 25 Dec 2026.
- Text 2: @伊利汗国完者都 on Zhihu (link in section 0), English translation by u/TCF518 on Reddit, as pasted by Matthew,
  25 Dec 2026. Quoted phrases are from the English translation.
- Earlier docs in this repo: PLAYER_REACTION_1_5_INTEGRATION.md, CONTROL_REWORK_0_8.md, CONTROL_EFFECTS_0_8_D3.md.
