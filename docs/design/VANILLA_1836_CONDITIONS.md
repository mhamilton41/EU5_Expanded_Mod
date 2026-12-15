# Vanilla conditions for the 1836 nations (Step 0a)

Read only, from the vanilla game folder on 15 Dec 2026. Nothing was copied into the repo and no script
was changed. This answers step 0a of [PATH_TO_1836.md](PATH_TO_1836.md). Paths are under
`game/in_game/` unless stated. Quotes are short and kept to the conditions.

## How formation works in vanilla (applies to every row below)

- Formables live in `common/formable_countries/00_formable_countries.txt`. `level` is the rank the
  country gets (4 empire, 3 kingdom, 2 duchy, 1 county, from `common/country_ranks/00_default.txt`). The
  readme says players and the AI "can only form of higher level", so a country already of that rank may
  not be able to take the formable by the normal route. I did not verify this; check it in the run.
- `rule` (historical, plausible, fantasy) is gated by the game rule `ahistorical_formable_countries`
  (`main_menu/common/game_rules/00_game_rules.txt`). The default is plausible, so `rule = plausible`
  formables (Germany, Italy) are allowed by default. If the run uses "no ahistorical", they are not.
- `required_locations_fraction` is the share of the listed regions or areas the country must own.
- Script never says when the AI clicks "form". Only `RUS_f` has an `ai_will_do` (value 1000). For the
  others the AI's choice is in game code I cannot read, so any "the AI will form it" claim has to come
  from the observer runs, not from this file.
- Formation by script (`form_country = formable_country:X`) is separate. The events below use it. I did
  not confirm whether it skips `potential` and `allow`; for `CHI_f` the event and the formable
  `potential` ("NOT exists middle_kingdom") look like they conflict, so this matters.

## The eight nations

| Nation | Rank / share | Must be true (AI) | Route | Least likely to be met in an observer run |
|---|---|---|---|---|
| Britain `GBR_f` | 3 / 75% of `great_britain_region` | British culture group; the Hundred Years' War ended; ENG, SCO, WLS, SBL each gone or a subject of the former | Formable only | Scotland and Wales folded in, and the 75% of the island. Also depends on how our HYW ends. |
| Prussia `PRU_f` | 2 / 75% of `prussia_area` | German culture group; not a military-order government; `nobles_land_rights` privilege; clergy power below 0.20 and nobles above 0.20; not at war | Formable, or event `flavor_teu.4` | The event is only for tag POL, until 1525, needs no PRU, TEU gone or a Polish subject, no war, and POL or TEU owning 85% of the area. A Teutonic Order that keeps its order government cannot use the formable. |
| Germany `GER_f` | 4 / 60% of north plus south German regions | German culture group; rule plausible. No `allow` block. | Formable only | Owning 60% of Germany. Nothing in script stops it, but nothing helps it either. |
| Holy Roman `HRE_f` | 4 / 75% | HRE member; `allow` is `always = no` | Event `hre.102` only | Not part of the 1836 target. Noted because it shares the German regions with `GER_f`. |
| Italy `ITA_f` | 4 / 75% of `italy_region` | Italian culture group; owns Milano, Florence and Naples, or holds the variable `gag_guelphs_winner_may_form_italy_without_location_requirements` | Formable only | Owning all three cities. The variable is set only for the winning Guelph leader when Guelphs and Ghibellines end with a Guelph win (`events/situations/guelphs_and_ghibellines.txt`), lasts 200 years, and then still needs 75%. |
| Russia `RUS_f` | 4 / 50% of `russian_region` plus Severia and Kursk areas, capital in them | Russian culture group; not a subject; owns Moscow, Novgorod, Tver and Vladimir | Formable, with `ai_will_do = 1000` | Being free of the Golden Horde, and holding all four cities. The Tatar Yoke organisation disbands when GLH loses its overlord status, falls below two members, or becomes a tribe-type location country (`common/international_organizations/tatar_yoke.txt`). |
| USA `USA_f` | 4 / 35% of `east_coast_region`, capital in it | British culture group, not Native American. `allow` is empty. | Formable only | A British-culture country that is free (colony independence) and holds 35% of the east coast with its capital there. |
| Japan `JAP_f` | 4 | `potential` is `always = no`: "Formed by event" | Only `common/situations/sengoku.txt` | The Sengoku situation has to start and then end. See below. |
| China `CHI_f` | 4 / 70% of the four China regions | Chinese culture group; no Middle Kingdom organisation; Red Turban situation not active | Formable, plus several events | Same conflict as above: it cannot be listed while the Middle Kingdom exists. See below. |

## Japan and the Sengoku situation

`sengoku` starts when the year is 1400 or later and the shogunate organisation has no leader, or its leader
has government power at most 50, stability at most 20, a civil war or a rebel above 90% progress, or at
least six members are in wars with one another. Its monthly spawn chance is "ultimate high".

It ends when any outcome is true: the shogunate is gone; fewer than two members remain; exactly two
remain (shogun and emperor, plus subjects); or every member is the shogun, a subject of the shogun, or a
building-type clan with fewer than three foreign-building locations. `on_ended` then makes the shogunate
leader (or the strongest threatening daimyo) form `JAP_f` and renames YMT to Japan.

Stall to watch: free daimyo that stay normal countries keep the shogunate at three or more members, so no
outcome fires and Japan is never formed. That is a reading of the script, to be confirmed in the run.

## `flavor_mch.17` (Proclamation of the Qing)

File `events/DHE/flavor_MCH.txt`. A historical event with `fire_only_once`, window 1337.1.1 to 1821.1.1,
`monthly_chance = 100`, and `tag = MCH`. The readme says only the tags listed in
`dynamic_historical_event` can get the event, so the country has to hold the tag MCH. The meaning of
`monthly_chance = 100` is not documented, so I do not know the firing rate.

Trigger: Jurchen culture group; ruler present; and either the Middle Kingdom does not exist or this
country leads it. Option a forms `CHI_f` only if the country is tag CHI or no CHI exists, then renames
it Qing. If another country holds CHI the option only renames.

Why the run never reached it:
- "Later Jin" is the same MCH tag. `flavor_mch.5` renames it with `change_country_name = MCH_LATER_JIN`,
  so tag MCH did exist in the run.
- "Imperial Manchu Tribes" is not in the vanilla localisation. It is probably the MCH tag shown with an
  empire rank and tribe government. That is a guess.
- So the failing part is the trigger: while a Middle Kingdom exists with a leader other than MCH, the
  event cannot fire. Whether the Middle Kingdom stayed in the run is for step 0b.

`MCH_f` itself needs 50% of six Manchurian areas and has `form_effect` that fires `flavor_mch.5`. It does
not touch the Middle Kingdom.

## The Middle Kingdom organisation

`common/international_organizations/middle_kingdom.txt`.

- Unique, has a leader country, no automatic leader change: `can_lead_trigger` is "is already the
  leader". It has no `auto_disband_trigger` ("always = no") and no leave for the leader. It cannot be
  disbanded by script in the file itself.
- Members join by recognising the leader as overlord; subjects join automatically each month. A joining
  country must not be at war, must not be rank empire, and must be in Asia or Chinese, Confucian,
  folk-Asian or Buddhist by culture or religion.
- Authority (`celestial_authority`, 0 to 100, starts 70) decays 0.1 a month and grows with the number and
  size of tributaries. Under 20 with low stability or government power, the leader can get the disaster
  `crisis_of_the_chinese_dynasty` (can only start in age 3 or later, not during Red Turbans).
- A leader changes only by script: `set_leader_country` in `rtr_recreate_middle_kingdom` (formation of
  `CHI_f`), in the Red Turban outcomes, and in `on_civil_war_annex` (the annexer of a leader in a civil war
  becomes leader). I did not find a rule that names a new leader when the leader simply vanishes by
  conquest. That gap may leave a Middle Kingdom with a dead or weak leader; this is an inference to test in the run.
- `CHI_f` form effect calls `rtr_recreate_middle_kingdom`, which makes the forming country leader, sets up
  Six Boards, and cores East Asia.
- `red_turban_rebellions` ends by rebel mandate, restored Yuan, or "dynastic interregnum"; it is also where
  the Middle Kingdom is re-made (I did not search for other places that remove it). It starts only if CHI exists, is a monarchy and
  has low stability, low legitimacy or unhappy estates.

## What to check in the observer runs (0b)

1. Does the Middle Kingdom exist at each save, and who leads it? That decides `flavor_mch.17` and `CHI_f`.
2. Is the Sengoku situation active, and how many shogunate members remain?
3. Who holds Scotland and Wales, and is the HYW over? (Britain.)
4. Does the AI ever take a formable at all, other than Russia? (No `ai_will_do` elsewhere.)
5. Do rank checks block formation? E.g. England as a kingdom against `GBR_f` level 3.

## Not read

AI formation code (not script), the Tatar Yoke and HRE dissolution rules in full, the Red Turban outcome
effects past the first lines, and the other `flavor_chi` events. No claim above depends on them except as
marked.
