# Code map

Paths are relative to the mod root. Behaviour is described in [BEHAVIOUR.md](BEHAVIOUR.md).

## Mod files by system

**Where general changes go.** A change that applies outside the Hundred Years' War (the 125%
independence rule, for instance) lives in a neutral file with a neutral name, not in an `fao_hyw_*`
file. Only Hundred Years' War content uses `hyw` in names. The base game's independence threshold is
very low (France would see independence wars a few months after the start, and the Golden Horde the
same), so such rules are meant for the whole world. (Owner, 14 Dec 2026.)

### Phased Hundred Years' War

| File | Contents |
|---|---|
| `in_game/common/scripted_effects/fao_hyw_effects.txt` | The core: monthly and daily checks, winner logic, treaties and land lists, war 1 homage branch, partner chain, total victories. Header lists the variables |
| `in_game/common/scripted_triggers/fao_hyw_triggers.txt` | Is this a HYW war; can the partner be courted |
| `in_game/events/fao_hyw_events.txt` | Events `fao_hyw.1` to `.4` and `.6` to `.11` |
| `in_game/common/peace_treaties/fao_hyw_peace.txt` | A never-allowed treaty that blocks negotiated peace |
| `main_menu/localization/english/fao_hyw_l_english.yml` | Event and treaty text |
| `main_menu/localization/english/replace/fao_war_names_l_english.yml` | War name override |

Events: `.1` treaty torn up, `.2` 1360, `.3` reconquest, `.4` 1429, `.6` white peace, `.7` French
win in war 1, `.8` England picks a partner, `.9` France may pay, `.10` partner joins, `.11` partner
stays out.

### Defecting subjects (allegiance Slice 1)

| File | Contents |
|---|---|
| `in_game/common/script_values/fao_allegiance_values.txt` | `fao_allegiance_pull`: needs `scope:actor` = the subject |
| `in_game/events/fao_allegiance_events.txt` | `fao_allegiance.1` (other crown decides), `.2` (old liege answers), `.3` to `.7` (hidden labels) |
| `in_game/common/scripted_effects/fao_allegiance_effects.txt` | `fao_allegiance_labels`: yearly, picks the label and sends `.3` to `.7` (stores nothing); `fao_remove_truce_both_sides`: removes a truce on both countries (used by `fao_end_truce_action` and `.2.c`) |
| `in_game/common/on_action/fao_on_actions.txt` | `fao_yearly_allegiance_labels` on `yearly_country_pulse` |
| `in_game/common/biases/fao_opinions.txt` | opinion modifier `fao_opinion_took_our_vassal` |
| `in_game/common/biases/fao_trust.txt` | trust modifier `fao_trust_took_our_vassal` (used by `fao_allegiance.2.b`) |
| `in_game/common/generic_actions/fao_allegiance_actions.txt` | `fao_end_truce_action`: the 24-month standing right to end the truce with the other crown (new file, not a vanilla copy) |
| `in_game/common/generic_action_ai_lists/fao_allegiance_list.txt` | AI list holding `fao_end_truce_action` (new file; without it the game logs a warning at start) |
| `main_menu/common/static_modifiers/fao_modifiers.txt` | `fao_truce_right`: country modifier marking that right (set in `fao_allegiance.1`, 24 months; a modifier, not a saved variable) |
| `in_game/common/generic_actions/hundred_years_war.txt` | `hyw_defect_action` effect and `ai_will_do` (vanilla copy, below) |
| `in_game/common/scripted_effects/fao_hyw_effects.txt` | `fao_switch_to_england` and `fao_return_to_france` set `fao_treaty_allegiance` |
| `main_menu/localization/english/fao_allegiance_l_english.yml` | event and opinion text |

### Administration map mode, Aquitaine and subject rules

| File | Contents |
|---|---|
| `in_game/common/scripted_effects/fao_effects.txt` | Location classification (relationship, zone, realm, layer), location modifiers, Aquitaine setup and end of homage, union loyalty |
| `in_game/common/scripted_triggers/fao_triggers.txt` | War involvement, the Hundred Years' War independence block, disloyal union, realm and distance tests |
| `in_game/common/scripted_triggers/fao_layer_triggers.txt` | Live layer rule for every country (0.8 step 1, neutral file): `fao_layer_1` to `fao_layer_5`, `fao_subject_level_3`, `fao_direct_level_3_subject`. Location scope; read by the map mode, stores nothing |
| `in_game/common/script_values/fao_values.txt` | 125% strength margin, for every subject in the world |
| `in_game/common/scripted_triggers/fao_independence_triggers.txt` | `fao_independence_war_allowed`: the world-wide independence war rule |
| `in_game/common/subject_types/fao_subject_types.txt` | `fao_french_fief_union` |
| `in_game/gfx/map/map_modes/map_modes.txt` | Vanilla copy plus the Administration map mode and fief stripes. The mode's colours and tier tests call `fao_layer_N` (live), not the stored `fao_tier` |
| `main_menu/common/static_modifiers/fao_modifiers.txt` | Label, loyalty, homage and control modifiers |
| `main_menu/common/named_colors/fao_colors.txt` | Stripe, layer and original country colours. `fao_admin_5` is layer 1, `fao_admin_1` is layer 5 |
| `main_menu/localization/english/fao_l_english.yml` | Modifier, map mode, tooltip and subject type text |
| `main_menu/gfx/interface/icons/` | Map mode and subject type icons |

### Hooks

`in_game/common/on_action/fao_on_actions.txt` is the entry point for everything that runs:

| When | Does |
|---|---|
| game start | set up Aquitaine, classify land, union loyalty |
| yearly (FRA) | reclassify land |
| owner or subject type change | update the affected land and loyalty |
| monthly | Aquitaine and contested colours, union loyalty, veteran flag, war phases, conquest status |
| before an England-France war | end homage, start the daily war score check |
| daily while at war (self-scheduled) | partner joins, war score check |

## Vanilla copies

Full copies of 1.4.9 files. Changes are marked `FAO`. All paths are under `in_game/`.

| File | The mod's change | SHA256 of vanilla original (first 16) |
|---|---|---|
| `gfx/map/map_modes/map_modes.txt` | stripes on Terrain and Political; Administration map mode appended | BE150357FB1DACDB |
| `common/casus_belli/hundred_years_war.txt` | no white peace or surrender; battles give up to 75% | F32F6C72E127D441 |
| `common/casus_belli/independence.txt` | war and strength restriction | EE70620AE357B015 |
| `common/casus_belli/resist_annexation.txt` | same restriction | 2889CD9FD0AD9667 |
| `common/international_organizations/independence_movement.txt` | no creating or joining while barred | 5E1A7085DDF95C04 |
| `common/situations/hundred_years_war.txt` | location-count and dated endings removed; French claim gated in the alternate branch | C4B8528F292F0C9B |
| `common/peace_treaties/claim_french_throne.txt` | disabled | 937C7B4D245DF597 |
| `common/generic_actions/hundred_years_war.txt` | papal mediation disabled; no French claim on England in the alternate branch; `hyw_defect_action` effect and `ai_will_do` (owner approved, 14 Dec) | F30739C6C490ED45 |

All eight hashes matched the installed game on 13 Dec 2026 (game 1.4.10). After a game patch, compare each
original's hash; if it differs, rebuild the copy and re-apply the mod's changes. In the game's
`game\in_game` folder:

```powershell
Get-FileHash common\situations\hundred_years_war.txt
```

## Saved variables

Adding or changing one needs the owner's approval.

| Scope | Variables | Meaning |
|---|---|---|
| global | `fao_hyw_step`, `_last`, `_countdown`, `_settled`, `_over`, `_watching` | war number, last winner, truce clock, treaty in force, war decided, daily check scheduled |
| global | `fao_hyw_alt`, `_partner`, `_bribed`, `_rolled`, `_pact`, `_pact_held` | alternate branch and partner chain |
| country | `fao_hyw_taken` | taken by the war 1 treaty |
| country | `fao_treaty_allegiance` | a treaty names this subject as its lord's; expires with the truce (days). Added 14 Dec, awaiting owner approval |
| country | `fao_disputed_fief`, `fao_settled_fief` | contested fief, or France has surrendered the claim |
| country | `fao_hyw_veteran`, `fao_admin_v3` | took a side in the war; one-time upgrade done |
| location | `fao_hyw_forfeited` | taken from England by the war 1 treaty |
| location | `fao_relationship`, `fao_tier`, `fao_realm`, `fao_zone` | classification; values listed at the top of `fao_effects.txt` |

## Editing

Edit script only with the game closed (editing while it ran was followed by a crash). Keep each
file's encoding; localization `.yml` needs UTF-8 with BOM.
