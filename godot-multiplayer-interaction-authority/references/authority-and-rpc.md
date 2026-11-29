# Authority and RPC

Load when defining who owns an object and how requests travel between client and server.

## Ownership table

| Field | Owner | Notes |
|---|---|---|
| Inventory contents / stacks | server | clients receive deltas |
| Slot claim (`slot_id`) | server | one global order |
| Interaction phase | server | clients predict locally only |
| Local input | client | sent as request, not state |
| Local camera / focus | client | never replicated |
| Actor transform | server with client prediction | corrections smoothed |

- Set `authority_id` on each interactable and container. On pickup, the server transfers authority and broadcasts the new id.
- If authority is unclear, default to server-owned. Ambiguity is the main source of duplicate items.

## RPC contract

```gdscript
# client -> server
@rpc("any_peer", "call_local", "reliable")
func request_interaction(interaction_id: StringName, target_id: int, slot_id: StringName, request_seq: int) -> void:
	# server validates: peer owns actor, target in range, preconditions pass, slot free
	pass

# server -> clients
@rpc("authority", "call_local", "reliable")
func interaction_state(interaction_id: StringName, phase: int, owner_id: int, slot_id: StringName, state_hash: int) -> void:
	pass
```

- Validate on the server even for `call_local` RPCs; the local caller is not trusted.
- Reject with `@rpc("authority", "reliable") func reject(request_seq: int, reason: StringName)`.
- Use unreliable RPC only for cosmetic transforms that can be dropped without breaking state.
- Ignore requests with `request_seq <= last_seq[peer_id]`. This deduplicates retransmits and out-of-order packets.

## Slot claims

- The server processes claims in arrival order. One claim per slot; a second claim returns `SLOT_TAKEN`.
- A release is also a server transaction and is broadcast before the slot is reused.
- Combine claim with the interaction's `APPROACH`/`ATTACH` phases: claim before pathing, commit on contact frame.

## Checklist

- [ ] Explicit authority table; default server-owned.
- [ ] Requests carry `request_seq`; server validates all preconditions.
- [ ] Reliable for state/slots, unreliable only for cosmetic transforms.
- [ ] Global slot claim order with `SLOT_TAKEN` rejection.
- [ ] Ownership commit on server contact-frame event.
