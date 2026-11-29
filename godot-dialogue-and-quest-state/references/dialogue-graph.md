# Dialogue graph

Load when defining dialogue nodes, conditions, choices, and event actions.

## Node types

| Type | Fields | Behavior |
|---|---|---|
| `line` | `speaker_slot`, `text_id` | shows a line, advances on input or signal |
| `choice` | `options[]` with `text_id`, `requires`, `target` | waits for a valid option |
| `condition` | `requires`, `true_target`, `false_target` | branch without showing text |
| `action` | `event_id`, `payload`, `next` | emits an event, then advances |
| `end` | — | closes dialogue and restores previous camera/mode |

- `speaker_slot` references a rig slot from the modular character skill, not a hardcoded scene path.
- `text_id` is a localization key. Never store display strings in graph logic.
- Every node has a stable `id`; edges target ids, not indices.

## Conditions

- Conditions read: `inventory.has(item_id, count)`, `quest.state(quest_id)`, `item.state(key)`, `interaction.state(actor_id)`.
- Conditions must be pure. If a condition needs to change state, use an `action` node instead.
- A failed choice condition is either hidden or shown disabled with a reason id; it is never treated as "no choice".

## Events

- `action` nodes emit `dialogue_event(event_id, payload)`. Quest, inventory, and camera systems subscribe independently.
- Example event ids: `talked_to`, `gave_item`, `opened_station`, `accepted_quest`. These are generic verbs; do not encode specific story text in ids.
- An event may be consumed by multiple objectives. Emission is one signal, not per-system calls.

## Flow rules

- Advance only on explicit input or a signal from the interaction state. Do not advance on a timer unless the node declares one.
- Cancel returns to the previous camera mode and clears the active dialogue state. No quest mutation from cancel.
- If a target node is missing or a condition errors, hold the current node and report the id once instead of silently ending.

## Checklist

- [ ] Stable node ids and typed nodes; no index-based edges.
- [ ] Conditions pure and read-only; actions emit shared events.
- [ ] Choice `requires` declared; failure is visible.
- [ ] Cancel restores camera and leaves quest state untouched.
