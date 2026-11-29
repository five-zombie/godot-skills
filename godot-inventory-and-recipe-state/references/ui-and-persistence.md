# UI and persistence

Load when binding inventory to UI or saving/loading character and item state.

## UI binding

- UI reads from inventory state and updates on `inventory_changed`. Do not poll item counts in `_process()`.
- Cache slot controls in `@onready var` dictionaries keyed by `container_id` / slot index.
- Only refresh the affected slots after a signal; full rebuilds cause flicker and allocation churn.
- Disable UI processing when no inventory panel is open, consistent with the performance skill.

## Save data

- Serialize `item_id`, `count`, state dictionary, container id, and slot index.
- Never serialize node paths, scene instances, or object references.
- Include a `version` field. Migrations convert old item ids or state keys before the data reaches gameplay systems.
- Save after a successful transaction signal, not in the middle of one.

## Profile integration

- `CharacterProfile` from the modular character skill and inventory are separate data objects linked by ids.
- Equipped items reference slots in the rig, but the rig does not own item data.
- On load, reattach visuals from ids and slots; do not reconstruct logic in the load routine.

## Checklist

- [ ] UI updates from signals, not per-frame polling.
- [ ] Only affected slots refresh; controls are cached.
- [ ] Save contains ids, counts, state, and version — no node paths.
- [ ] Equipped items reference rig slots; the rig owns no item data.
