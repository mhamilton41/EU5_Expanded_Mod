# Testing reference
Only verified commands belong here.

## Console (new 1337 campaign; backtick opens it)
```
effect fao_hyw_init = yes
effect c:ENG = { declare_war_with_cb = { target = c:FRA type = casus_belli:cb_hundred_years_war } }
effect c:FRA = { random_current_war = { save_scope_as = w } white_peace = scope:w }
effect c:ENG = { remove_truce_with = c:FRA declare_war_with_cb = { target = c:FRA type = casus_belli:cb_hundred_years_war } }
```
In order: set up the mod's war state, declare, end the war, clear the truce and declare again.

- Enter one command at a time; a multi-line paste runs as one.
- Computer-use typing of long strings goes through the clipboard and can paste old text. Type in
  pieces of 15 characters or fewer, and click the input again after clicking elsewhere.
- The end command picks a random French war: use it only while France has one war. It is a console
  white peace, so none of the mod's victory results apply.
- Victory: `occupy_war_enemies` while playing the winner (`tag ENG` / `tag FRA`). `run_months N`
  advances time (there is no `run_days`). The score can slip, so the daily check must be running.
- Skip the wait for a war result: after `occupy_war_enemies`, `effect c:FRA = { fao_hyw_check_war_score = yes }`.
- Move a subject: `effect c:FOI = { fao_move_subject = { to = c:ENG type = vassal } }`. Release one:
  `effect c:FRA = { cancel_subject = c:AUV }`.
- Partner chain: `effect set_global_variable = { name = fao_hyw_partner value = 1 }` (1 Brittany, 2
  Flanders), then as France `event fao_hyw.9`, or `effect c:FRA = { fao_hyw_pact_succeeds = yes }`,
  `fao_hyw_partner_joins` once the war is on, or `fao_hyw_roll_pact`.
- The console prints gold changes (`We gain +N`), which gives exact refund amounts.
- Gold: `effect c:ENG = { add_gold = N }` (`add_gold N` alone is not a command).
- Test a condition: `effect if = { limit = { <triggers> } add_gold = 1 }` reports gold only if true.
- Events and state: `event fao_hyw.8`, `effect set_global_variable = { name = fao_hyw_countdown value = N }`.
- The situation becomes active only after the Robert d'Artois event is settled.
- `cb =` instead of `type =` starts a No Casus Belli war (ignored by the mod, logs a script error).
- A player-controlled country does not declare automatically.

## Driving the game with computer use (verified 15 Dec 2026, game 1.4.10)
- Start: `Start-Process "steam://rungameid/3450310"`, wait about 25 s. The Paradox launcher is for EU4 only.
  Request access for `Steam`, `paradox launcher.exe` and (once running) `eu5.exe`, with clipboard write.
- Stop: `Stop-Process -Id <eu5 id>`. The playset "mod" loads the mod folder; New Game from the menu
  starts a 1337 observer game (`tag FRA`, then "Play as France").
- Console: backtick opens it, then click the input box (about 216,566 on a 1456x819 frame) before
  typing every time. Typing without the box focused sends the letters to the game as hotkeys. Long
  strings paste fine; the first Return after typing sometimes needs repeating.
- Escape opens the game menu: do not use it to close panels. Close with the panel's own button.
- Situation panel: click the first banner in the top bar (about 492,62). Actions are listed under
  "Main Actions". The action named "Betray our Allegiance" is a different vanilla action; the mod's
  defection chain is "Attempt Defection" (`hyw_defect_action`). Hovering shows requirements.
- The situation starts after 1 June 1337 once `event hundred_years_war.200` is settled ("ill-advised"
  option), then `run_months 2`. `run_cancel` stops a run. Event pop-ups pause the run.
- Tags: Artois `ARS`, Brittany `BRI`, Armagnac `AMG`. `c:ART` is Arlat.
- An event can be fired for testing with its scopes saved first, and the options then run correctly:
  `effect c:BRI = { save_scope_as = actor c:ENG = { trigger_event_non_silently = fao_allegiance.1 } }`.
  For `fao_allegiance.2` also `c:ENG = { save_scope_as = fao_patron }`. The console line and the
  tooltips then show `ERROR: actor` text; ignore it.
- `effect c:ENG = { add_spy_network = { target = c:BRI value = 60 } }` works.
- Hidden labels: `effect c:BRI = { fao_allegiance_labels = yes }` as the subject (event .3 to .5) or
  as the lord with a spy network of 50 or more (.6, .7).
- Peace for the truce tests: `effect c:FRA = { random_current_war = { save_scope_as = w } white_peace = scope:w }`.
- Ownership checks: `effect c:BRI = { if = { limit = { overlord ?= c:ENG } add_gold = 3 } }` prints a
  gain only if true. Use a different amount per check.

## Logs (`Documents\Paradox Interactive\Europa Universalis V\logs`)
- A long session rotates `error.log` into `error.1.log` to `error.3.log` (about 1 MB each); read all four.
- While a `fao_allegiance.1` or `.2` pop-up is open for a country that is not its target, the game
  redraws it every frame and logs hundreds of "Undefined event target" and `fao_patron` errors a second
  (the tooltips have no scopes). Log noise only; it stops when the pop-up is closed.
- Check every log written during the run, not only `error.log`.
- `error.log`: check first.
- `debug.log`: loader detail, including keys "defined in multiple files" (not in error.log). It also
  echoes console commands, so filter out `console.cpp` lines when searching.
- `game.log`: events loaded, save loading. The `error_*.log` files are snapshots of earlier tests.

## Overriding vanilla text
`main_menu/localization/english/replace/<name>_l_english.yml`, UTF-8 with BOM, vanilla key and
placeholders kept, entry indented one space:
```yaml
l_english:
 HUNDRED_YEARS_WAR_NAME: "The $NUM$$ORDER$ War of the Hundred Years War"
```
The "defined in multiple files" message in debug.log is expected.
