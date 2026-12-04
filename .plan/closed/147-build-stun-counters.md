---
id: 147
title: Build stun counters
type: task
mode: HITL
status: closed
blocked_by: []
claimed: false
---

## Question

Build stun counters (CR 122.1d) as [closed/102-stun-counters-and-tap-hooks.md](../closed/102-stun-counters-and-tap-hooks.md) decided, so a stunned permanent's untap is replaced by removing a stun counter.

## Notes

- Follow the Resolution of 102 for the helper, the stun count read, the TODOs, the tests and the docs.
- One `Engine` method handles every untap attempt. `untap_step` and the untap side of `flip_tapped` call it.
- Add `CounterKind::Stun` to every match: `script/decode.rs`, `script/globals.rs`, `scenario/build.rs` and `host/src/wire/event.rs`.
- This is a Lua API change, so check `docs/lua/stubs/game.lua`.

## Resolution

Built as "Stun counters and tap hooks" decided, on `phase5/build-stun-counters` (PR #4, CI green on 012a837).

- `Engine::attempt_untap` in `engine/turn.rs` handles every untap attempt. `untap_step` and the untap side of `flip_tapped` call it, after their own checks that the permanent is tapped and on the battlefield. It skips a phased-out permanent (CR 702.26b). It adds the committed stun count to the stun deltas already in the event list. Above 0, it proposes `CounterAdded { Stun, -1 }` and pushes no `Untapped` (CR 122.1d, 614.5, 614.6). Otherwise it untaps.
- `CounterKind::Stun` is `"Stun"` and `Game.Counter.Stun` in Lua, `"stun"` in scenarios and an additive `WireCounterKind::Stun`. `PROTOCOL_VERSION` stays 1. The replay pin did not move, so `BEHAVIOUR_REV` stays 10.
- The TODOs 102 asked for are in place. The `Untap` TODO was narrowed to the non-stun would-untap replacements (CR 614, 616.1).
- `stun_counters.rs` has 10 tests, and the scenario and wire names each have a unit test. The Lua stub, `game-constants.md`, `not-available-yet.md`, the backlog, `scenario_format.md` and `docs/implementation/40-stun-counters.md` are updated.
- One sonnet auditor approved on round 1. The decision report is `.plan/assets/147-build-stun-counters-report.md`.
- Left open: the `docs/wiki` submodule counter list omits `Stun`, and the "no Lua becomes tapped/untapped condition" TODOs in `types/ability.rs` are stale.
