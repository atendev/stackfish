---
id: 118
title: Build battlefield setup card scripts
type: task
mode: AFK
status: closed
blocked_by: [93]
claimed: false
---

## Question

Build what 093 decided: `pub fn Engine::run_battlefield_card_scripts(&mut self) -> Vec<(ObjectId, ScriptError)>`, the harness call after `Engine::new(state)` that panics on a failure, and the `build_initial_state` panic for a scripted battlefield card that also sets `trigger_operation`, `mana_ability` or `continuous_effect`.

## Notes

- Origin 093. The full decision, including the call order, the skipped sources, the once-only doc comment and the tests, is in `closed/093-scenario-battlefield-scripts.md`. Follow the CLAUDE.md implementation loop on a `phase5/` branch.
- Move the Kess scenario (`permissions/kess_rider_cast.toml`) to a battlefield setup and drop its cast-first workaround.
- Update `docs/scenario_format.md` (the `script` field and the "pick one" rule) and `DESIGN.md`. No Lua API change.
- No proof-game card. Check that the seed 9 pin does not move.

## Resolution

Built on `phase5/battlefield-setup-card-scripts`. CI run 43397775220 passed on f8572ee. The decision report is `assets/118-build-battlefield-setup-scripts-report.md`.

`Engine::run_battlefield_card_scripts` runs the script of every battlefield object with a non-empty `Inline` source, in `ObjectId` order. It returns the failures, writes no event and leaves `off_battlefield_scripts_run` alone. Its doc comment warns that a second call registers every ability twice. `report.rs` calls it after `Engine::new` and the `Pending*` registrations, and panics on the first failure with the card key. `build_initial_state` panics when a battlefield setup card with a resolved script also sets `trigger_operation`, a non-empty `mana_ability` or `continuous_effect`. `mana_ability = []` stays legal.

Kess starts on the battlefield. `scenario_format.md`, `DESIGN.md` and implementation notes 38 and 41 cover the change. The Lua API is unchanged. Five engine tests and ten scenario tests cover the decision's list plus a stack object and the empty `mana_ability` case. The seed 9 pin did not move, and `BEHAVIOUR_REV` stays 10. A haiku auditor approved the requirements in round 3 and a sonnet auditor approved the build in round 2.
