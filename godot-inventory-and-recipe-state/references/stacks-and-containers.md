# Stacks and containers

Load when defining item entries, stack rules, and container slots.

## Item entry

```gdscript
class ItemEntry:
	var item_id: StringName
	var count: int
	var state: Dictionary = {}  # contents, hygiene, charge, etc.
```

- Item definitions (`max_stack`, `stackable`, display name) live in a separate `Resource` table keyed by `item_id`.
- State that affects identity (clean vs dirty, water vs juice) prevents stacking. State that is purely cosmetic does not.
- Never put a `Node`, `PackedScene`, or `Gd` reference in `ItemEntry`.

## Container slots

- A container owns a fixed list of slots with stable ids: `hand_r`, `backpack_0`, `pot_0`, `table_0`.
- Empty is `item_id = &"none"`, `count = 0`, not a missing slot object.
- Placement slots come from the scene rig/station contract, but the inventory data owns the item ids.

## Stack rules

- `add()` first tries to fill existing compatible stacks, then opens a new slot if capacity allows.
- `remove()` takes from stacks in a deterministic order so UI and tests stay stable.
- Splitting a stack is its own transaction with its own signal.

## Capacity and rejection

- Capacity is a container property (`slots`, `weight_limit`, or both).
- Check capacity before mutating. A rejected add returns a reason code such as `FULL` or `INCOMPATIBLE`.
- Do not partially fill and then fail; that creates half-applied state.

## Checklist

- [ ] Item entries contain ids, counts, and state only.
- [ ] Stacking respects compatibility rules; differing state never merges.
- [ ] Empty slots are explicit values.
- [ ] Capacity checked before mutation; rejection is atomic.
