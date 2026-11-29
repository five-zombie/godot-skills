# Meeting and exchange

Load this file for greetings, dialogue approach, giving or receiving items, and trade.

## Meeting

- Both actors stop, face each other with a short rotation tween (~0.2 s), hold briefly, then exchange a signal or start dialogue.
- Give each actor a `stand_point` with left/right offsets so they do not overlap.
- Do not snap either actor to face the other instantly.
- If either actor is already interacting, reject or queue the request instead of interrupting the current state.

```gdscript
func _face(target: Node3D) -> void:
	var dir := target.global_position - global_position
	var t := create_tween()
	t.tween_property(self, "global_rotation", Vector3(0.0, atan2(dir.x, dir.z), 0.0), 0.2)
```

## Exchanging an item

- The item has a source socket (for example giver `hand_r`) and a destination socket (receiver `hand_r` or `item_socket`).
- Flow: giver reaches → item stays with giver until contact → receiver's hand arrives → at the contact frame, `reparent.call_deferred(destination_socket, true)`.
- Prefer continuous hand motion over fade/scale tricks. Fade is a last resort when a hand-off animation is unavailable.
- Emit `item_transferred(from, to, item_id)` and update inventory/profile data only after that signal. Do not infer ownership from distance.
- Cancel returns the item to its original socket along the same tween path, leaving data unchanged.
- "No item in hand" is an explicit state, not a missing node.

## Checklist

- [ ] Facing is tweened; stand points prevent overlap.
- [ ] Ownership changes on the contact signal, not on proximity.
- [ ] Cancel returns the item to its original socket.
- [ ] Dialogue and animation trigger from named signals, not frame polling.
