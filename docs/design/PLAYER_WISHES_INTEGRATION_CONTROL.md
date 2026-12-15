# What players want for integration, control and cores: research

Status: research only (15 Dec 2026). Nothing built, no script read or changed. Feeds the 0.8 design
([CONTROL_REWORK_0_8.md](CONTROL_REWORK_0_8.md)) and Matthew's request to redo integration and control.

## 0. How to read this

- **What players said** is marked "Players". **My inference** is marked "Inference". Keep them apart.
- "Seen in" counts the threads I actually read that raise the idea. It is **not** a vote and not a survey.
  About ten threads were read: five Paradox forum threads in full or in part (the fetch tool truncated long
  ones at about 100,000 characters, so late replies were not read), one Steam thread, three Reddit threads
  (the first page of comments only), and the 1.3 and 1.4 patch notes. Several other Reddit threads were seen
  only as titles and excerpts and are listed under "Headline only".
- Forum like counts are approximate. Some threads date from 1.2 to 1.3, before 1.4 changes. Some complaints
  may already be softened; the mod targets 1.4.9.
- Matthew's own complaints are the yardstick: integration should not use cabinet members and should not take
  about 100 years; control is poor around Plymouth and near Scotland for England; land taken in France sits at
  about 0 control.

## 1. Sources read

| Tag | Source |
|---|---|
| F1 | [We need a Control rework](https://forum.paradoxplaza.com/forum/threads/we-need-a-control-rework.1942251/) (Paradox forum) |
| F2 | [Ideas About Control & Proximity](https://forum.paradoxplaza.com/forum/threads/ideas-about-control-proximity.1938739/) |
| F3 | [The control system is ahistorical and is hurting the game](https://forum.paradoxplaza.com/forum/threads/the-control-system-is-ahistorical-and-is-hurting-the-game.1893821/) |
| F4 | [Control Rework Ideas: Cores, Population Satisfaction, Regulars and Forts](https://forum.paradoxplaza.com/forum/threads/control-rework-ideas-cores-population-satisfaction-regulars-and-forts.1924717/) |
| F5 | [Integration of provinces seems worse than in EU4](https://forum.paradoxplaza.com/forum/threads/integration-of-provinces-seems-worse-than-in-eu4.1879082/) |
| F6 | [Conquered locations must have 0 control](https://forum.paradoxplaza.com/forum/threads/conquered-locations-must-have-0-control.1743349/) (includes a Paradox developer reply) |
| F7 | [Control is the biggest issue EU5 has](https://forum.paradoxplaza.com/forum/threads/control-is-the-biggest-issue-eu5-has.1929521/) |
| S1 | [EU5 control/proximity to capital mechanic is complete garbage](https://steamcommunity.com/app/3450310/discussions/0/569288501510698187/) (Steam) |
| R1 | [Integrating provinces takes so long...](https://www.reddit.com/r/EU5/comments/1ovrlsp/integrating_provinces_takes_so_long/) (r/EU5) |
| R2 | [Integrating provinces needs a serious rework](https://www.reddit.com/r/EU5/comments/1ox8uwf/integrating_provinces_needs_a_serious_rework/) |
| R3 | [Never using my cabinet to integrate](https://www.reddit.com/r/EU5/comments/1pd1xx7/never_using_my_cabinet_to_integrate/) |
| P | Patch notes: [1.3](https://eu5.paradoxwikis.com/Patch_1.3), [1.4](https://eu5.paradoxwikis.com/Patch_1.4) |

**Headline only (not read):** [integration takes decades](https://www.reddit.com/r/EU5/comments/1ovvggn/integration_takes_decades/)
("10-30 yrs to integrate simple provinces"), [more than half a century for a two-province minor](https://www.reddit.com/r/EU5/comments/1tkha8l/i_came_back_to_eu5_after_a_long_break_and_like/),
[why is integrating so long](https://www.reddit.com/r/EU5/comments/1uz4qk6/why_is_integrating_territories_so_long/),
a Steam Workshop mod ["Unlimited Integration"](https://steamcommunity.com/workshop/filedetails/?id=3599897048)
(speeds up cabinet integration). They show the complaint is common; I did not count them in "Seen in".

## 2. Integration

**Players: the complaint.** Integration takes decades, and one conquest ties up the whole cabinet.
"The whole cabinet is busy with integrating them for like 50 years" (R2). "My cabinet members spend 100% of
their time having to integrate conquered provinces" (R1). A 100-skill cabinet member spent about 50 years on
the London province as France (R1). Coring low-control land "ties up a cabinet slot for over a decade" (F5).

**Players: the workaround.** Many say the cabinet is not worth using: release a one-province vassal, enforce
culture, and annex it later (R2, R3, F5). In R3 the base cabinet bonus is +1, halved by low control and cultural
tradition. Some defend the cabinet: assisted integration is about 10 years against about 100 automatic early on
(R3). Others say it is meant to be a bottleneck and eases after the second age (R1, R2, F5).

| # | Idea | Seen in | Fits Matthew |
|---|---|---|---|
| I1 | Make integration much faster, especially early | R1, R2, R3, F5 (+ headlines, Workshop mod) | Yes: "not 100 years" |
| I2 | Take integration off the cabinet (it should happen without tying up a slot) | R1, R2, R3, F5 | Yes: "no cabinet members" |
| I3 | Speed driven by things the player can see (culture, religion, control, proximity) and not a flat cabinet number | R1, F5 (Gorton) | Partly |
| I4 | Closing the vassal-release-annex loophole (annexed subject land should not integrate for free) | F5 (AndrasX, Froonk), R3 | Neutral: a side effect to watch |

Players on the other side: slow integration limits blobbing and "EU3 took decades to core land" (F5, R2, R1).
No source asked for removing the cabinet from integration outright; what is asked is "not so slow" (I1) and
"not the whole cabinet" (R1, R2). **Inference:** Matthew's "no cabinet members" is a stronger version than any
player thread asked for, but it fits what R1 and R2 complain about. The thread evidence supports a simple
version: integration runs by itself at a speed set by visible factors (I3), and the cabinet is at most a bonus.

## 3. Control and proximity

**Players: the complaint.** Control is "purely just based on distance from the capital" and drops to zero two
provinces away (S1). "Half of most countries land is useless" at the start date (F7). Conquest is "completely
useless" beyond a few provinces (S1); "control being tied mainly to distance from the capital is deeply
ahistorical" (F3). Terrain hurts: "you need a nice flat area for control to spread" (S1); mountains hurt Persia
(F7). One poster says the system forces "becoming a circle" (F7).

| # | Idea | Seen in | Fits Matthew |
|---|---|---|---|
| C1 | Soften distance: percent decay or logarithmic decay instead of flat loss per jump; cap proximity's share of max control (a mod exists at 35%); fewer terrain maluses; 100% inside a radius around the capital | F1 (Gyrvendal, Daamned, Retnuh111), F2, F3, F7 (donbg), S1 (tonypa) | Yes: Plymouth, Scotland |
| C2 | Local anchors: every city, provincial capital, fort or governor seat gives proximity or control; "make all cities a proximity center" | F1 (Metz, endtield), F2, F3 (Governor's Palace, noble-staffed buildings), F4 (forts, army), F7 (Ruck), S1 | Yes: Plymouth, Scotland, France |
| C3 | Pop satisfaction, unrest, legitimacy or estate loyalty as a major control source (so happy land holds control without being near the capital) | F1 (OP, Undead Martyr), F3 (Revhe), F4, S1 | Partly: helps France if satisfaction can be earned |
| C4 | Different control rules per government type (a merchant republic strong in ports, weak inland) | F1 (blallo) | Not directly |
| C5 | Cheaper upkeep for buildings in low-control land, so holding it is not punished | F1 (Gyrvendal) | Partly |

Players on the other side: control "limits the snowballing seen in EU4"; "easier early control would push
players to blob non stop like in EU4" (F7, F3 replies); "control is fine, use port buildings, temples, bailiffs,
governors" (S1, F3). **Inference:** the strongest cluster is C1 plus C2. Both give land far from the capital a
floor without simply raising everything, which answers the "blobbing" objection.

**Why England's land near London and Scotland is low (Inference, not from the threads).** The threads do not
discuss England. Plymouth is far from London in proximity terms mainly through terrain and missing roads, which
matches the terrain and "two provinces from the capital" complaints (S1, F7). The mod's own rule may add to it
(`fao_weak_control_2`, -10% max control on layer 2 land, and the layer 1/2 split at 110 map units); that is a
mod-side check for the design thread, not a player finding.

## 4. Control on newly conquered land (France)

- **Players:** one thread argues conquered land should start at 0 control with a "recently conquered"
  debuff on growth (F6, ibvfteh, Furleppe). Others want 50 control for the player's own culture and 0 for
  others (F6, Slickers), or a quick drop from 50-80% over 3 to 6 months (F6, Briloner). Paradox's reply in the
  same thread: control used to cap instantly at maximum and was changed to a slow decay.
- **Players:** "What is the point of conquering land if it has almost no material use because control will
  always be low until much later" (F3 page 2, via search excerpt). A conquest-heavy playstyle is "boring"
  because expansion gives "no tax increase, not more troops, but higher costs" (F7).
- **Patch 1.4 (P):** occupied land now has a 10% control floor, levies and manpower are gated by control, and
  "Conquest Migrations" fill the demographic gap with settlers of the conqueror's primary culture. "Encourage
  Migration" helps after conquest. So Paradox is already moving toward "conquest needs follow-up".

| # | Idea | Seen in | Fits Matthew |
|---|---|---|---|
| K1 | A temporary "recently conquered" or "new administration" state: low control at first that recovers on a clear schedule, with the same speed for land of the player's culture | F6 | Yes: "0 control, useless" |
| K2 | Faster control recovery for accepted culture or religion; flat bonus for matching culture | F6 (Briloner), F5 (Gorton, religion), R1 | Yes |

**Inference:** France is where K1 matters most. Matthew's complaint is that land is "basically useless";
the player evidence is that the problem is the permanent low ceiling, not the low start. A visible, finite
recovery path (K1 with K2) is the shape that satisfies both "conquest should be hard" and "not useless".

## 5. Cores

**Players:** cores are slow and "feel like a leftover from older games" (F1, mrflagio). A proposal to remove
the core system entirely and move its bonus to satisfaction and military presence (F4); cores "need +50%
accepted culture for just +20 control" (F4). Cores with no proximity should not raise slider costs without
giving base control (F1, Astro Jupiter).

| # | Idea | Seen in | Fits Matthew |
|---|---|---|---|
| O1 | Drop or shrink the core step: integrated land gives the control bonus (about +30% max control); cores only add local proximity efficiency | F2, F4, F1 | Yes: removes a second slow step |
| O2 | Annexed subject land should not hand out free cores | F5 | Neutral |

Replies on F4 pushed back: EU4 cores cost admin mana and corruption, and CK3 control drops after conquest and
recovers one county at a time (F4, EricHalop). **Inference:** O1 is the one cores idea that also helps
integration: if "integrated" already gives most of what "core" gives, the second wait disappears.

## 6. The five or six most popular ideas, ranked by thread count

| Rank | Idea | Seen in (threads) | Matthew's complaint it fits |
|---|---|---|---|
| 1 | C2 Local anchors (cities, provincial capitals, forts, governors give proximity/control) | 6 | Plymouth/Scotland, France |
| 2 | C1 Softer distance decay, fewer terrain maluses, proximity capped | 5 | Plymouth/Scotland |
| 3 | I1 Faster integration | 4 (+ 4 headlines, Workshop mod) | "100 years" |
| 3 | I2 Integration not tied to the cabinet | 4 | "no cabinet members" |
| 5 | C3 Satisfaction/unrest as control source | 4 | France (earned control) |
| 6 | O1 Core step shrunk or removed | 3 | "100 years", France |
| 7 | K1/K2 Recent-conquest state that recovers, faster for accepted culture | 3 | France "0 control" |

## 7. What this does not settle

- No source measured how common each view is. A rise in count means more threads, not more players.
- Defenders of the current system exist in every thread; the strongest argument is blobbing, which any change
  to C1/K1 must answer.
- Whether the script can change integration speed and proximity at all is open: see
  [VANILLA_CONTROL_FINDINGS.md](VANILLA_CONTROL_FINDINGS.md) (the proximity formula and the max-control
  scaling are hard-coded; modifiers `local_max_control`, `global_integration_speed_modifier`,
  `local_monthly_control` exist). Which of these ideas the mod can build is a design question for the next
  session, one question at a time.
