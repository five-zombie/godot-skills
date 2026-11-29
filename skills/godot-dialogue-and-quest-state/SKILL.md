---
name: godot-dialogue-and-quest-state
description: Rules for dialogue graphs and quest objectives in Godot 4.4+ — dialogue nodes, speaker and choice state, condition-gated lines, quest objective trees, event-driven progress, and transactional reward hand-off. Use this skill when dialogue choices desync with quest progress, objectives complete out of order, or rewards are granted twice.
metadata:
  short-description: "Connect dialogue choices to idempotent quest objectives and rewards"
---

# Godot Dialogue & Quest State

## Purpose and scope discipline

- Keep conversation and quest progress as data-driven state, not as scene-node lifetimes.
- Target version: Godot 4.4+.
- Use for dialogue graphs, choices, quest objectives, and reward hand-off.
- Core principle: **dialogue and quests react to the same interaction events.** Dialogue never mutates quest state directly; both consume a shared event stream.
- Minimal diff: change affected nodes, objectives, and event bindings, not the whole story graph.
- Related skills: `godot-character-interaction-transitions` for contact signals and actor slots, `godot-inventory-and-recipe-state` for transactional reward grants, `godot-navigation-and-crowd-behavior` for `navigation_failed` events that can unlock fallback dialogue.

## Shared rules

### Dialogue graph

- A dialogue is a `Resource` graph of nodes: `line`, `choice`, `condition`, `action`, `end`.
- Each node has a stable `id`. No node id is derived from array index or scene order.
- Conditions read game state read-only: inventory counts, quest flags, item state, interaction state. They never write.
- Actions emit events: `dialogue_event(event_id, payload)`. Quest and inventory systems subscribe; dialogue does not call them.
- Choices are explicit values with a `requires` condition. A choice whose condition fails is hidden or disabled, not silently skipped.

### Quest objectives

- A quest has `quest_id`, `state` (`INACTIVE`, `ACTIVE`, `COMPLETED`, `FAILED`), and an objective tree.
- Objectives are leaf conditions: `talked_to`, `item_collected`, `item_delivered`, `station_used`, `area_entered`.
- Progress is event-driven. Objective completion is idempotent: the same event twice does not double-complete.
- Group objectives use `all` / `any` with explicit order where order matters. Order comes from preconditions, not from a timer.
- A failed precondition leaves the objective unchanged and reports why; it does not partially advance the group.

### Rewards and atomic hand-off

- Reward grants are transactions from the inventory skill: validate destination capacity first, then grant all rewards, then emit one signal.
- A quest can only transition to `COMPLETED` after its reward transaction succeeds.
- On reload, `COMPLETED` quests are not re-granted. Track reward transaction ids for deduplication.

### Presentation and performance

- Dialogue UI reads the current node from a blackboard-like state object; it does not poll the graph in `_process()`.
- Cache the active speaker slot and UI controls. Update on node-change signals only.
- Disable dialogue UI processing when no dialogue is active.

## Evidence discipline

- Read [evidence-and-assumption-control.md](references/evidence-and-assumption-control.md) before claiming that behavior exists, is implemented, is fixed, is faster, or is validated.
- Record material claims in [evidence-ledger-template.md](references/evidence-ledger-template.md) with claim, evidence, status, and next validation step.

## Validation checklist

- [ ] Dialogue is a Resource graph with stable node ids and explicit node types.
- [ ] Conditions are read-only; actions emit events instead of calling systems directly.
- [ ] Choices declare `requires`; failed conditions are visible as disabled/hidden.
- [ ] Quest objectives are event-driven and idempotent.
- [ ] Order enforced by preconditions; no partial group completion.
- [ ] Rewards are atomic grants with deduplication on reload.
- [ ] UI updates from signals and is disabled when inactive.
- [ ] Minimal diff: only involved nodes, objectives, and bindings changed.

## Guides

- `references/dialogue-graph.md`
- `references/quest-objectives-and-rewards.md`
