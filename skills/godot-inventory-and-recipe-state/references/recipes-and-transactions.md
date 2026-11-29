# Recipes and transactions

Load when implementing cooking, crafting, item conversion, or actor-to-actor exchange.

## Command shape

Each command has three phases:

1. `requires(items, tools, station, capacity)` — read-only validation.
2. `apply()` — mutate data only if validation passed.
3. `emit()` — one `inventory_changed` signal with the delta.

If phase 1 fails, phases 2 and 3 do not run. A cancel restores a snapshot of the affected entries rather than guessing.

## Recipes

- Recipe data: `inputs` (`item_id` + count), `outputs`, `tools`, `station`, and optional `order`.
- Preconditions are checked in declared order: pot placed, ingredients added, then station active.
- Consume all inputs and produce outputs in one transaction. No partial consumption.
- Station state (`active`, `temperature`, `progress`) is data too; the animation/VFX reads it rather than owning it.
- A failed recipe leaves items where they were and reports the missing precondition.

## Actor exchange

- Validate source ownership and destination capacity before touching either inventory.
- Hand-off timing comes from the interaction skill's contact frame; ownership changes only after that signal.
- On cancel, the item stays with the original owner and no signal is emitted.

## Dirty lifecycle interaction

- Releasing a used glass or plate runs the hygiene rule from the taxonomy skill as part of the same transaction.
- Water-only held glass remains usable until release; do not mark it dirty on sip.

## Checklist

- [ ] Commands validate before writing and emit at most one signal.
- [ ] Recipes consume/produce atomically and enforce order by preconditions.
- [ ] Exchange validates both sides before mutation.
- [ ] Cancel restores previous state without partial changes.
