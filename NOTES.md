# French Administrative Overhaul - v0.5.0 notes

Built against EU5 1.4.9. Needs a new campaign.
Handoff and test results are in DEVELOPMENT_LOG.md.

## What it does

### Administration map mode
Layers are worked out from the current situation. Search for it in the map mode picker; it is
not in the Government list.

| Layer | Rule | Colour |
|---|---|---|
| 1 Direct control | crown-owned, within 110 map units (about 180 km) of the capital | royal blue |
| 2 Local administration | other crown-owned land; English crown land outside Great Britain | light blue |
| 3 Semi-autonomous region | direct appanage, fiefdom, dominion or Aquitaine homage | teal |
| 4 Autonomous region | vassals and everyone further down | gold |
| 5 Military control | integration level "conquered" | orange |

French crown land in layer 2 has -10% max control. There are no other control penalties.

### Aquitaine
Starts as a French fief in union with England. Homage ends when the Hundred Years' War is
active or France and England are at war.

### Subjects
- -50 loyalty for a direct French subject in a union with England or with a country outside the war.
- Involved subjects cannot declare independence or use an independence movement during the war.
- Subjects of England, France and past participants fall under the 160% strength rule
  before and after the war.
- Scripted event wars are not covered.

### Phased Hundred Years' War
No surrender or negotiated peace. A war ends by script at 99.5 war score, checked daily.

| War | Historical winner | Result when they win | Truce (months) |
|---|---|---|---|
| 1 | England | greater Aquitaine and Calais | 108 |
| 2 | France | Aquitaine cut to the Gascon coast | 120 |
| 3 | England | the north and Paris; Burgundy allied | 60 |
| 4 | France | total French victory | none |

- The same side winning two wars in a row wins everything.
- A total victory has no pop-up of the mod's own.

### French win in war 1 (alternate history)
- Treaty: France takes Aquitaine and English land in France (Channel Islands stay English) and
  English subjects there; English cores in France removed; England gets a 20-year homage
  modifier; English overlordship of Scotland ends. 240-month truce. Only England restarts.
- 24 months before the truce ends England courts Brittany or Flanders (4 months of trade and tax
  income), or sails alone. France may pay (6 months) to keep the partner loyal. 12 months before,
  the partner decides: 65% yes (35% if France paid).
- If Flanders is already an English subject, a free option records it as aligned: no roll, no
  French payment. It stays out if England loses it (saved variable `fao_hyw_pact_held`).
- Revenge war: a French win is total victory; an English win returns the forfeited land and
  cores, then applies the 1360 treaty (war 2 follows).

Saved country variable `fao_hyw_taken` (user-approved; `fao_hyw_effects.txt`):
- Set by `fao_hyw_treaty_homage`: on each subject of England or Aquitaine (capital in France or
  Flanders; Aquitaine itself excluded) that is a French subject after the treaty moves it.
- Read by `fao_hyw_return_forfeited` (English win in the revenge war): marked countries that are
  still direct French subjects become English vassals. Any that have left France stay put.
- Cleared from every country by `fao_hyw_clear_alt`, which runs after either scripted result of
  the revenge war (after the return on an English win; on a French win it is only removed).

A proposed `fao_hyw_stall_fallback` was removed after the reviewer rejected it: it left partner
variables behind and fired outside Hundred Years' War wars. It is not in the mod.

Open problems:
- Found 8 Dec 2026: a Hundred Years' War war that ends without a scripted result leaves no
  countdown, so no next war is scheduled. In the alternate branch its variables (including
  `fao_hyw_taken`) also stay. To be redesigned and tested separately.

Found 7 Dec 2026:
- C. The war 1 treaty pop-up (fao_hyw.7) did not appear when the war ended (one run). It displays
  correctly when fired from the console.
- D. England is not Scotland's overlord at the start and the Balliol civil war carries on, so the
  Scotland clause has little visible effect.
- E. Vassals can defect during a truce (vanilla `hyw_defect_action`). Not to be blocked outright:
  to be handled by the allegiance design.
- Likely cause of Flanders turning English (from game files and a "Brewer of Gent" notification,
  not observed directly): hundred_years_war.220 raises liberty desire, the disloyal vassal uses
  `hyw_defect_action`, and hundred_years_war.230 makes it an English vassal.

Review findings on the partner changes, not fixed:
- The free Flanders option gives up the chance of Brittany; the AI picks it about half the time.
- English-held Brittany, or Flanders in union (not subject) with England, is not offered.

Changed in code by commit af0b2ab (its message records in-game tests of Brittany freed after
English subjecthood, independent Flanders and English-subject Flanders; re-test list below):
- The fao_hyw.8 options recheck their conditions when chosen.
- France is refunded (6 months of income at the time of the roll) if Flanders is English at the
  roll after France paid; fao_hyw.9 has its own text when England holds Flanders.
- A French win in the revenge war breaks England's alliance with its chosen partner. French total
  victory no longer makes independent contested or settled fiefs, such as a war partner, French
  subjects; Normandy and Burgundy are still handled separately (was finding 4).
- Subjects taken by the war 1 treaty return on an English revenge win (was part of finding 5).

Minor review findings, not fixed (old finding 5 was partly confirmed in game, which part is not
recorded; the others not tested):
1. A partner England has allied itself before the roll is reported as refusing.
2. A player-controlled partner gets no choice.
3. If England chooses late, France's payment can come after the roll and do nothing.
4. (Changed by af0b2ab, see above.)
5. After an English revenge win Aquitaine does not exist (possible error.log noise in war 2).
6. Aquitaine land outside France and Flanders is not returned.
7. The Scotland white peace only covers a war where England and Scotland are the leaders.
8. Vanilla flavor_eng.2 (1400+) could end the situation if England also loses Jersey.

Passed tests are listed in DEVELOPMENT_LOG.md.

## Not yet tested in game
- No recorded in-game pass (af0b2ab): taken subjects returning on an English revenge win; the
  alliance break on a French revenge win; France's refund; the fao_hyw.9 held-Flanders text.
- English-held Flanders freed before the revenge war (should stay out); Flanders turning English
  after England or France paid; AI choice between the partner options.
- Revenge chain: Flanders as partner, a failed roll, a player England declaring by itself.
- Contested-country stripes after wars 1, 2 and 4, and Terrain map mode stripes.
- The 160% strength rule for English subjects.
- Five-layer administration rules.
- English total victory.

## Known cosmetic issues
- War names are overridden to "Nth War of the Hundred Years War" (tested in game), in
  main_menu/localization/english/replace/fao_war_names_l_english.yml. The number counts every war
  under this name, so extra England-France wars push it up. debug.log notes the key as "defined in
  multiple files"; that is expected for an override. After a patch, confirm HUNDRED_YEARS_WAR_NAME
  still exists with the same placeholders.
- "England has won!" can show on a French result. It is the game's WAR_WON_OTHER_COUNTRY
  message, shared by all wars, so changing it would affect every war.

## Open design points
- Dominions are in layer 3.
- Starting values, land lists and truce lengths are first proposals (fao_hyw_effects.txt).
- Imperial Flanders is not separated from Crown Flanders.

## After a game patch
These are full copies of vanilla files under in_game. Compare each original's hash with the
1.4.9 value; if it differs, rebuild the copy and re-apply the mod's changes.

| File | SHA256 of vanilla original (first 16) |
|---|---|
| gfx/map/map_modes/map_modes.txt | BE150357FB1DACDB |
| common/casus_belli/independence.txt | EE70620AE357B015 |
| common/casus_belli/resist_annexation.txt | 2889CD9FD0AD9667 |
| common/casus_belli/hundred_years_war.txt | F32F6C72E127D441 |
| common/international_organizations/independence_movement.txt | 5E1A7085DDF95C04 |
| common/situations/hundred_years_war.txt | C4B8528F292F0C9B |
| common/peace_treaties/claim_french_throne.txt | 937C7B4D245DF597 |
| common/generic_actions/hundred_years_war.txt | F30739C6C490ED45 |

Hash command (run in the game's `game\in_game` folder):

```powershell
Get-FileHash common\situations\hundred_years_war.txt
```

Edit script files with the game closed (editing while it ran was followed by a crash).
