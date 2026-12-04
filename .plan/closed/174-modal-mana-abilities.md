---
id: 174
title: Modal mana abilities
type: grilling
mode: HITL
status: closed
blocked_by: []
claimed: false
---

## Question

What does a "choose one" mana ability need (CR 605.3b, 700.2), so the load error that 115 put on mana modes in an activated `:SetModes` can be lifted?

## Notes

- Found by 115. The activated builder refuses a mode that adds mana, because a modal mana ability would skip the stack and the mode choice has no place in a mana activation today.
- Questions to settle: where the mode is announced for an ability that does not use the stack, how a Payment Decision lists a modal mana ability, and whether the proof bot can pay with one.
- The gap is also in code TODOs and `docs/lua/not-available-yet.md`.

## Resolution

Decided in auto mode. The load error on `AddMana` and `AddManaChoice` modes in an activated `:SetModes` stays. A scan of the card database found 30 modal activated abilities and none with a mode that adds mana, so no card needs the shape. The existing TODOs and docs stay.

The design, if a card ever needs it:
- The mode is announced on `ActivateAbility.modes` in the same action (CR 601.2b, 602.2b, 700.2a). CR 605.3b leaves no later point for a Decision.
- Each activation is judged by its chosen modes. An activation whose chosen modes have no target and could add mana is a mana ability (CR 605.1a, 700.2c), and one that chooses a targeted mode uses the stack (CR 605.5a).
- A Payment Decision lists the ability with the `modes` range `ActivateEntry` already has, limited to modes that have no target and add mana (CR 605.3a). The bot's pick stays open, and the proof deck gains no card.

Found while answering: `AddMana` and `AddManaChoice` on a spell, a trigger or a spell or trigger mode load without error and resolve from the stack as a no-op. A throwaway test confirmed it. Two tickets were surfaced: a build ticket to resolve mana added by spells and stack abilities (CR 605.5a, 605.5b), and a grilling ticket for triggered mana abilities (CR 605.1b, 605.4a).

Report: [assets/174-modal-mana-abilities-report.md](../assets/174-modal-mana-abilities-report.md).
