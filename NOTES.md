# French Administrative Overhaul - v0.5.0 notes

Built against EU5 1.4.9. Needs a new campaign.
The full development log, including test details, is in DEVELOPMENT_LOG.md.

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
- 24 months before the truce ends England courts Brittany or Flanders, or sails alone.
  France may pay to keep the partner loyal. 12 months before, the partner decides: 65% yes
  (35% if France paid).
- Revenge war: a French win is total victory; an English win returns the forfeited land and
  cores, then applies the 1360 treaty (war 2 follows).

Failures found in game (7 Dec 2026), not fixed:
- A. England usually cannot afford a partner (12 months of trade and tax income): with 335 gold at
  the 24-month event, only "sail alone" was offered.
- B. Flanders was not offered even with enough gold: it had become an English subject (cause not
  established), and `fao_hyw_can_court` excludes English subjects.
- C. The war 1 treaty pop-up (fao_hyw.7) did not appear when the war ended (one run). It displays
  correctly when fired from the console. Other treaty pop-ups appeared.
- D. England is not Scotland's overlord at the start and the Balliol civil war carries on, so the
  Scotland clause has little visible effect (the England-Scotland truce is added).

- E. (reported by the user) Vassals can still defect during a truce. This is the vanilla
  `hyw_defect_action` ("Betray our Allegiance"), which is allowed in peacetime; it triggers
  hundred_years_war.230. Probably the cause of B (not confirmed).

Minor review findings, not fixed (4 confirmed in game; 5 partly; the others not tested):
1. A partner England has allied itself before the roll is reported as refusing.
2. A player-controlled partner gets no choice.
3. If England chooses late, France's payment can come after the roll and do nothing.
4. A total French victory leaves the partner independent and allied to England.
5. After an English revenge win Aquitaine does not exist (possible error.log noise in war 2),
   and subjects moved to France are not returned.
6. Aquitaine land outside France and Flanders is not returned.
7. The Scotland white peace only covers a war where England and Scotland are the leaders.
8. Vanilla flavor_eng.2 (1400+) could end the situation if England also loses Jersey.

## Tested in game
- Aquitaine setup: overlordship, union, label, Political map stripes.
- Loyalty penalty (Aquitaine, Mortain).
- Daily war score check; wars 1 to 3 resolve and advance; war 4 French victory.
- Unconditional Surrender is blocked in a Hundred Years' War war.
- War names: 1st and 2nd War; other war names unchanged.
- Map mode colours (before the five-layer rewrite).

- War 1 French treaty: Aquitaine and Ponthieu to France, Jersey stays English, English cores in
  France gone, homage modifier, England-Scotland truce, 240-month countdown, situation stays active.
- Revenge chain with Brittany: 24-month event, French warning and payment, 12-month roll,
  Brittany leaves France, allies England and joins the war England declares.
- Revenge war: French win is total victory; English win returns land and cores, removes homage,
  applies the 1360 treaty and moves to war 2.
- War 3 pop-up "The Dual Monarchy's Frontier": text, option, timing, Paris, Normandy, Burgundy.
- Contested stripes appear on English subjects once the treaty is torn up (plain English shade
  during the truce). They are faint and the base colour looks more English than French.
- A French subject's independence movement action is greyed out during the war (vanilla rules may
  contribute).
- error.log: no mod entries during these runs.

## Not yet tested in game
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
