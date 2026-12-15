# How the mod behaves (v0.5.0)

Built against EU5 1.4.9. Needs a new campaign. Bugs and test status are in
[STATUS.md](../STATUS.md); the files behind each system are in [CODE_MAP.md](CODE_MAP.md).

## Administration map mode

**World-wide since 0.8 step 1 (15 Dec 2026, display only, not tested in game).** The colours and the layer
line of the tooltip are worked out live for every country in the world, with one rule. Nothing is stored for
them. Search for "Administration" in the map mode picker; it is not in the Government list. The legend and the
mode's description explain the five layers; each location tooltip names its layer and the reason.

| Layer | Rule (every country) | Colour |
|---|---|---|
| 1 Direct control | land of an independent country, within 110 map units (about 180 km) of its capital, reached by land | royal blue |
| 2 Local administration | the rest of an independent country's land (far away, or English land overseas) | light blue |
| 3 Semi-autonomous region | land of a direct subject of an independent country whose subject type is vanilla level 3 (appanage, fiefdom, dominion, familial governor, pronoia, secessionists, the mod's union fief) | teal |
| 4 Autonomous region | land of every other subject, including subjects of subjects | gold |
| 5 Military control | integration level "conquered" (not tributaries) | orange |
| none | unowned land, or land held by a tributary | grey |

The distance test is not scaled to realm size yet, and "across the sea" is still the English-only rule.
French land keeps its zone and relationship tooltip text (stored variables, refreshed yearly); the layer in
that text is the live one. The stored `fao_tier` is not read by the map mode any more; it still drives the
modifiers below until the control step.

French crown land in layer 2 has -10% max control (stored layer, French only; to be dropped in the control
step, decision D3). There are no other control penalties. Zone names (Champagne, Picardy and so on) are
tooltip text only.

## Aquitaine

Starts as a French fief in union with England. Homage ends when the Hundred Years' War is active or
France and England are at war; it then returns to the vanilla English fiefdom.

## Subjects

- -50 loyalty for a direct French subject in a union with England or with a country outside the war.
- **General (whole world):** every subject falls under the 125% strength rule. An independence war
  (or resisting annexation) is allowed only if the rebel side is at least 25% stronger than the
  overlord. The base game's threshold is far lower, which would let France or the Golden Horde be
  torn apart soon after the start.
- **Hundred Years' War only:** direct subjects of England and France cannot declare independence or
  use an independence movement while the war situation is active (including truces). Subjects of
  their allies are free.
- Scripted event wars are not covered.

## Defecting subjects (allegiance Slice 1, built 14 Dec 2026, not tested in game)

"Betray our Allegiance" (`hyw_defect_action`) is still available to a disloyal subject of England or
France, in a truce too. What changed is what follows:

1. The other crown gets event `fao_allegiance.1` and decides. The AI weighs the subject's Pull
   (`fao_allegiance_pull`, hidden, about -100 to +100): below 20 it mostly refuses, from 40 it
   usually accepts (about 70%). Refusing gives a little prestige.
2. If accepted, the subject becomes a vassal of the other crown, as before (severe liberty desire,
   truce with its new lord, 10-year cooldown on the action).
3. The old liege gets event `fao_allegiance.2` and chooses: let them go (prestige loss); protest
   (opinion and trust penalties against the other crown, no war; the trust modifier
   `fao_trust_took_our_vassal` is -20 and fades by 2 a year); or end the truce with the other crown without
   penalty (only that crown, only at this moment) and take a subjugation casus belli on the
   defector for 15 years. The AI fights when it is stronger than the other crown
   and not at war.
4. Pull counts: the other crown's share of the two crowns' strength, bankruptcy and civil war at home,
   liberty desire and missing loyalty, a competing claim (the war situation, a ruler of the other
   crown's dynasty), the subject's opinions of both crowns, the border distance to the other crown,
   -30 if a treaty names the subject, -5 if the crowns are in a truce.
5. The 1360 treaty, the reconquest and the 1429 treaty set `fao_treaty_allegiance` on the subjects they
   move, for the length of the truce. Taking such a subject is a breach: Pull is lower, and both
   events say so.

Not in this slice: secret talks, a yearly check across Europe. The trust penalty is built (protest option
only; `fao_trust_took_our_vassal`: -20, fades 2 a year).

**Standing right to end the truce (built 15 Dec 2026, not tested in game).** When the other crown
accepts a defector (`fao_allegiance.1`, option "We receive their homage"), the old liege gets the country
modifier `fao_truce_right` for 24 months. While it lasts, England or France has the action "End the
Truce" (`fao_end_truce_action`, in the Hundred Years' War situation): it removes the truce with the other
crown on both sides (fix 15 Dec: it first cleared only the actor's own truce; not yet retested), with no truce-break penalty, and uses the right up. It works only against the other crown, and
only while a truce between the crowns exists. Choosing "End the truce... and make them pay" in
`fao_allegiance.2` spends the right as well. The action ends the truce only; unlike that event option it
gives no casus belli on the defector. The AI uses it when it is at least half as strong as the other crown
and not at war.

### Hidden allegiance labels (built 15 Dec 2026, not tested in game)

The Pull number is never shown. Once a year, for each subject of England or France that could use
"Betray our Allegiance" (capital in the France region or the Brabant, Flanders or Holland areas, the
Hundred Years' War situation active), where the subject or its lord is a player, a label is shown as
a one-button event. Nothing is stored (no new saved variable).

| Label | Pull | Subject (a player) | Lord (a player) |
|---|---|---|---|
| Loyal | below 20 | `fao_allegiance.3`, every year | nothing |
| Wavering | 20 to 59 | `fao_allegiance.4` | `fao_allegiance.6`, only with a spy network of 50 or more in the subject |
| Ready to leave | 60 and up | `fao_allegiance.5` | `fao_allegiance.7`, same spy network rule |

The design's "in talks" label becomes "ready to leave" until secret talks exist. A lord with too little
spy network, or whose subject is loyal, sees nothing, so silence does not tell a lord which of the two it is.
Pull's "restless" and "wavering" bands are one label.

## Phased Hundred Years' War

No surrender or negotiated peace. A war ends by script at 99.5 war score, checked daily. When the
truce ends, the historical winner of the next war declares it (a player gets the casus belli).

| War | Historical winner | Result when they win | Truce (months) |
|---|---|---|---|
| 1 | England | greater Aquitaine and Calais | 108 |
| 2 | France | Aquitaine cut to the Gascon coast | 120 |
| 3 | England | the north and Paris; Burgundy allied | 60 |
| 4 | France | total French victory | none |

- The same side winning two wars in a row wins everything. England: union with France as senior
  partner. France: English vassals in France become French, Normandy is annexed, England keeps only
  Calais and loses its cores in France.
- A total victory has no pop-up of the mod's own.
- Disabled: claiming the French throne by treaty, papal mediation, the location-count victories and
  the dated stalemate (the Reformation-age stalemate remains).
- Land lists and truce lengths are first proposals (`fao_hyw_effects.txt`).

## French win in war 1 (alternate history)

- Treaty: France takes Aquitaine and English land in France (Channel Islands stay English) and
  English subjects there; English cores in France removed; England gets a 20-year homage modifier;
  English overlordship of Scotland ends. 240-month truce. Only England restarts.
- 24 months before the truce ends England courts Brittany or Flanders (4 months of trade and tax
  income), or sails alone. France may pay (6 months) to keep the partner loyal. 12 months before,
  the partner decides: 65% yes (35% if France paid).
- If Flanders is already an English subject, a free option records it as aligned: no roll, no French
  payment. It stays out if England loses it (saved variable `fao_hyw_pact_held`).
- France is refunded if Flanders is English at the roll after France paid.
- Revenge war: a French win is total victory and breaks England's alliance with its partner.
  Independent countries such as that partner stay independent. An English win returns the forfeited
  land, cores and taken subjects, then applies the 1360 treaty (war 2 follows).

Saved country variable `fao_hyw_taken` (user-approved):

- Set by `fao_hyw_treaty_homage`: on each subject of England or Aquitaine (capital in France or
  Flanders; Aquitaine itself excluded) that is a French subject after the treaty moves it.
- Read by `fao_hyw_return_forfeited` (English win in the revenge war): marked countries that are
  still direct French subjects become English vassals. Any that have left France stay put.
- Cleared from every country by `fao_hyw_clear_alt`, which runs after either scripted result of the
  revenge war (after the return on an English win; on a French win it is only removed).

The partner-alliance break, the return of taken subjects, the refund and the held-Flanders text passed
in game on 13 Dec (results in [STATUS.md](../STATUS.md)).

`fao_switch_to_england` (the 1360 treaty's AMG, IJO, AST, COM, PER, VNT and ANG, and the 1429
treaty's list) moves a country to England only while it is still a French subject. One that has left
France stays where it is (fixed 15 Dec 2026, not tested in game).

A proposed `fao_hyw_stall_fallback` was removed after the reviewer rejected it: it left partner
variables behind and fired outside Hundred Years' War wars. It is not in the mod.

## Known cosmetic issues

- War names are overridden to "Nth War of the Hundred Years War" (tested in game). The number counts
  every war under this name, so extra England-France wars push it up. debug.log notes the key as
  "defined in multiple files"; that is expected for an override. After a patch, confirm
  `HUNDRED_YEARS_WAR_NAME` still exists with the same placeholders.
- "England has won!" can show on a French result. It is the game's `WAR_WON_OTHER_COUNTRY` message,
  shared by all wars, so changing it would affect every war.

## Open design points

- Dominions are in layer 3 in the script. The owner's tentative view (15 Dec 2026) is layer 4, because
  they are more autonomous than vassals; not built.
- Starting values, land lists and truce lengths are first proposals.
- Imperial Flanders is not separated from Crown Flanders.
