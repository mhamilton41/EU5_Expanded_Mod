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
- Gold: `effect c:ENG = { add_gold = N }` (`add_gold N` alone is not a command).
- Test a condition: `effect if = { limit = { <triggers> } add_gold = 1 }` reports gold only if true.
- Events and state: `event fao_hyw.8`, `effect set_global_variable = { name = fao_hyw_countdown value = N }`.
- The situation becomes active only after the Robert d'Artois event is settled.
- `cb =` instead of `type =` starts a No Casus Belli war (ignored by the mod, logs a script error).
- A player-controlled country does not declare automatically.

## Logs (`Documents\Paradox Interactive\Europa Universalis V\logs`)
- `error.log`: check first.
- `debug.log`: loader detail, including keys "defined in multiple files" (not in error.log).

## Overriding vanilla text
`main_menu/localization/english/replace/<name>_l_english.yml`, UTF-8 with BOM, vanilla key and
placeholders kept, entry indented one space:
```yaml
l_english:
 HUNDRED_YEARS_WAR_NAME: "The $NUM$$ORDER$ War of the Hundred Years War"
```
The "defined in multiple files" message in debug.log is expected.
