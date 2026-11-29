# Prediction and reconciliation

Load when predicted carries, mounts, or hand-offs snap back on correction.

## What a client may predict

- Local actor movement within the interaction approach band.
- Local animation parameters: reach, carry, focus camera mode.
- Local intent markers for a pending request, shown as "waiting" rather than committed ownership.

A client must not remove an item from its inventory, mark a slot occupied globally, or move another peer's actor.

## Sequence buffer

- Keep entries of `{request_seq, predicted_state, timestamp}` for unacknowledged requests.
- On `interaction_state`, compare `state_hash` with the predicted entry.
- Match: drop the entry and keep prediction. Mismatch: reconcile.

## Reconciliation

1. Apply the authoritative `phase`, `owner_id`, and `slot_id` immediately for shared state.
2. Replay any later local inputs that are still valid against the new state.
3. Correct the local actor transform over 0.1–0.2 s with delta smoothing.
4. On `reject`, discard the predicted entry and restore the last confirmed state; surface `reason` to UI.

- Never correct another peer's actor from a client. Only the authority sends cross-peer corrections.
- If the correction magnitude exceeds a threshold, treat it as a desync: request a full snapshot for that object id rather than a large snap.

## Snapshots and desync recovery

- Server sends periodic `state_hash` for shared containers and slots at a slow interval.
- A client detecting a mismatch reports once with `object_id` and its local hash.
- Server responds with authoritative state for that object only, not a full world resync.
- Save/load and reconnect use the same stable `object_id` / `slot_id` scheme as the inventory and persistence skills.

## Checklist

- [ ] Prediction limited to local actor and animation; no cross-peer prediction.
- [ ] Sequence buffer with hash comparison.
- [ ] Corrections smoothed; large mismatch requests a scoped snapshot.
- [ ] Reject rolls back to last confirmed state with a reason.
- [ ] Stable ids; no node paths across peers.
