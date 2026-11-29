---
name: godot-inventory-and-recipe-state
description: Rules for item stacks, containers, recipes, and transactional exchange in Godot 4.4+ — adding/removing items, transferring between actors or containers, cooking and crafting preconditions, atomic hand-off, dirty item state, and UI synchronization. Use this skill when implementing inventory, cooking, crafting, loot, trade, or any system where item ownership changes and a cancel must leave no half-applied state.
metadata:
  short-description: "Manage stacks, recipes, and atomic item ownership changes"
---

# Godot Inventory & Recipe State

## Purpose and scope discipline

- Treat items as data, not scene nodes. Inventory state is owned by a `Resource` or `RefCounted` object; scenes only render that state.
- Target version: Godot 4.4+.
- Use for adding/removing items, moving them between actors and containers, recipes, cooking, trade, and loot.
- Core principle: **every mutation is a validated transaction.** Validate all preconditions first, then apply, then emit one signal. A cancel restores the previous valid state.
- Minimal diff: change the affected inventory/container and its UI binding, not unrelated scene code.
- Related skills: `godot-character-interaction-transitions` for hand-off contact frames and item sockets, `godot-modular-character-customization` for profile data, `godot-character-animation-locomotion` for carry/reach animation states, `godot-dialogue-and-quest-state` for transactional quest rewards, `godot-multiplayer-interaction-authority` when ownership crosses peers, `gdscript-performance-memory-cpu` for cached refs and no per-frame polling.

## Shared rules

### Items, stacks, and containers

- An item entry is `item_id`, `count`, and optional state such as `contents` or `hygiene`. Never store a Node reference inside inventory data.
- A container has a stable `container_id` and explicit slots. An empty slot is a value, not a missing node.
- Stack rules live in item data: `max_stack`, `stackable`, and whether state must match for stacking.
- Do not merge items with different state (for example, clean vs dirty glass) into one stack.

### Transactions and signals

- Route all mutations through commands such as `add`, `remove`, `move`, and `consume`.
- Each command has `requires` and `effects`. Validate everything before writing anything.
- Emit one `inventory_changed(container_id, item_id, delta)` signal after a successful transaction. UI reacts to that signal; it does not poll in `_process()`.
- On failure or cancel, no state changes and no signal is emitted.

### Recipes and cooking

- A recipe declares `inputs`, `outputs`, `tools`, `station`, and optional `order`.
- Preconditions come from item data and station state: required items present, tool available, station active. Order is enforced by preconditions, not by hardcoded timers.
- Consume inputs and produce outputs in the same transaction. Partial consumption on cancel is forbidden.
- This composes with the object taxonomy skill: `pot on stove`, `ingredients added`, then `stove active` are preconditions chained in order.

### Exchange between actors

- Actor-to-actor transfer is atomic: validate source ownership and destination capacity first, then remove from A and add to B in one transaction.
- If B is full or rejects the item, nothing moves. Never remove first and discover the failure later.
- Ownership changes on the interaction skill's contact signal, not on proximity.

### Dirty state and persistence

- `hygiene` and `contents` live on item data, not on meshes. The water-only held-glass exception from the taxonomy skill applies here too. Fluid immersion from the interaction skill's surface-response reference applies `wet` state through the same transaction, using `call_deferred()` when the change originates in a physics callback.
- Serialize `item_id`, `count`, state, and container ids. Never serialize node paths.
- Include a `version` field in saved data so migrations can be written when the item table changes.

## Evidence discipline

- Read [evidence-and-assumption-control.md](references/evidence-and-assumption-control.md) before claiming that behavior exists, is implemented, is fixed, is faster, or is validated.
- Record material claims in [evidence-ledger-template.md](references/evidence-ledger-template.md) with claim, evidence, status, and next validation step.

## Validation checklist

- [ ] Inventory state is data; no Node references stored inside it.
- [ ] Stacks respect `max_stack` and do not merge differing state.
- [ ] All mutations validate before writing; cancel leaves no partial change.
- [ ] One signal per successful transaction; UI never polls per frame.
- [ ] Recipes enforce order through preconditions and consume/produce atomically.
- [ ] Actor exchange validates destination capacity before removing from source.
- [ ] Dirty/contents state and versioned ids are what get saved, not scene paths.
- [ ] Minimal diff: only affected inventories, containers, and UI bindings changed.

## Guides

- `references/stacks-and-containers.md`
- `references/recipes-and-transactions.md`
- `references/ui-and-persistence.md`
