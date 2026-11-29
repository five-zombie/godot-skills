---
name: godot-multiplayer-interaction-authority
description: Rules for authoritative multiplayer interactions in Godot 4.4+ — who owns an item or slot, RPC direction and validation, prediction and reconciliation for local actors, slot claim ordering, and desync recovery without teleporting. Use this skill when online interactions duplicate items, two clients claim the same slot, hand-offs disagree between peers, or a predicted carry snaps back.
metadata:
  short-description: "Authorize, validate, and reconcile online interactions in Godot"
---

# Godot Multiplayer Interaction Authority

## Purpose and scope discipline

- Make interaction state agree across peers without duplicating items or fighting over slots.
- Target version: Godot 4.4+.
- Use for online hand-off, carrying, mounting, station use, and any interaction that changes shared state.
- Core principle: **the server owns shared state; clients own input and presentation.** A client may predict its own actor, never another actor's inventory.
- Minimal diff: change the authority contract, RPCs, and reconciliation for the involved interaction only.
- Related skills: `godot-character-interaction-transitions` for interaction phases and slots, `godot-inventory-and-recipe-state` for atomic transactions, `godot-navigation-and-crowd-behavior` for slot claims, `godot-world-occupancy-and-traffic-lanes` when lane occupancy and junction slots are shared, `godot-character-animation-locomotion` for predicted animation states.

## Shared rules

### Authority model

- One authoritative peer (server or host) owns: inventory contents, slot ownership, quest/dialogue events, interaction phase.
- Clients own: local input, camera, predicted local actor transform up to the server correction.
- Every mutable object has an `authority_id`. When it changes, authority transfers on the server and is RPC'd to peers.
- Do not let two peers write the same field. If a field has no clear owner, make it server-owned.

### RPC direction and validation

- Client → server: `request_interaction(interaction_id, target_id, slot_id, request_seq)`.
- Server → clients: `interaction_state(interaction_id, phase, owner_id, slot_id, state_hash)` and `reject(request_seq, reason)`.
- The server re-validates every request: proximity, preconditions, slot free, ownership. Never trust client-declared success.
- Rate-limit requests per peer by `request_seq`; ignore stale or duplicate sequences.
- Use reliable RPC for state changes and slot claims; use unreliable for cosmetic transform updates that can be dropped.

### Transaction ordering

- All slot claims and inventory mutations go through the server's transaction system from the inventory skill.
- Slot claim order is global on the server: first valid `request_seq` wins. Other peers receive `reject(SLOT_TAKEN)` and keep their item.
- A hand-off completes only on the server's contact-frame event; client prediction shows intent, not committed ownership.

### Prediction and reconciliation

- A client may predict its **own** actor: local movement, reach animation, and camera focus. It does not predict item removal from its inventory until the server confirms.
- Keep a small buffer of unacknowledged `request_seq` entries with predicted state.
- On `interaction_state`, compare `state_hash`. If it matches, drop the buffered entry. If not, reconcile by replaying later inputs or snap only the local actor to the server state.
- Reconcile smoothly: correct velocity and transform over a short window. Do not teleport other actors or move another peer's character.
- If a request is rejected, roll back the local prediction to the last confirmed state and show a reason, not a silent snap.

### Desync and hygiene

- Send periodic `state_hash` snapshots for shared containers and slots; clients report mismatch once, not every frame.
- On mismatch, the server resends authoritative state for that object only.
- Never serialize node paths across peers. Use stable `object_id` and `slot_id`, consistent with inventory persistence.
- Disable interaction processing for objects not visible or not relevant to a peer, consistent with the performance skill.

## Evidence discipline

- Read [evidence-and-assumption-control.md](references/evidence-and-assumption-control.md) before claiming that behavior exists, is implemented, is fixed, is faster, or is validated.
- Record material claims in [evidence-ledger-template.md](references/evidence-ledger-template.md) with claim, evidence, status, and next validation step.

## Validation checklist

- [ ] Every shared field has one `authority_id`; server owns inventory, slots, and phases.
- [ ] Client requests include `request_seq`; server revalidates proximity and preconditions.
- [ ] Slot claims ordered globally; losers get `reject` with a reason.
- [ ] Ownership changes only on server contact-frame event.
- [ ] Prediction limited to the local actor; no prediction of other inventories.
- [ ] Reconciliation via hash + buffered seq; smooth local correction, no teleporting others.
- [ ] Stable ids, no node paths; mismatches resend only affected objects.
- [ ] Minimal diff: only involved authority, RPCs, and reconciliation changed.

## Guides

- `references/authority-and-rpc.md`
- `references/prediction-and-reconciliation.md`
