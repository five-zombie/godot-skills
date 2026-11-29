---
name: godot-character-interaction-transitions
description: Rules for believable character-to-character and character-to-object interactions in Godot 4.4+ — meeting and greeting, exchanging items, hand-carrying characters or objects, mounting and dismounting vehicles, and any approach-align-transition-attach flow. Use this skill when an interaction feels too magical or teleporty, when characters swap items, pick each other up, or ride vehicles, and when designing named interaction slots, distance thresholds, and clean release or cancel states.
metadata:
  short-description: "Design phased, non-teleporting character and object interactions"
---

# Godot Character Interaction Transitions

## Purpose and scope discipline

- Make interactions read as physical events, not teleports. Every interaction is a phased state machine with a named slot, a timed transition, and an explicit release.
- Target version: Godot 4.4+.
- Applies when two actors meet, exchange an item, hand-carry an actor or object, or use transportation.
- Core principle: **no instantaneous transform writes while an actor is in a physics callback.** Position changes happen through interpolation, animation, or deferred reparenting.
- Minimal diff: add the interaction state to the actors involved. Do not refactor unrelated AI, rigs, or animation trees.
- Related skills: `gdscript-performance-memory-cpu` for physics discipline, deferred calls, and cached references; `godot-modular-character-customization` for named slots and attachment contracts; `godot-character-animation-locomotion` for contact-frame blends and IK; `godot-inventory-and-recipe-state` for item ownership and transactional exchange; `godot-navigation-and-crowd-behavior` for `APPROACH`, avoidance, and slot claims; `godot-camera-framing-and-feedback` for focus modes and contact-driven shake; `godot-dialogue-and-quest-state` for interaction events that advance objectives; `godot-multiplayer-interaction-authority` when interactions run online; `godot-world-occupancy-and-traffic-lanes` for fixtures, props, and vehicles sharing road space; `gdext-rust-performance-migration` only for a measured heavy-simulation bottleneck.

## Universal interaction contract

### Phases

`DETECT → APPROACH → ALIGN → TRANSITION → ATTACH → ACTIVE → RELEASE → IDLE`, with `CANCEL` reachable from any phase.

- **DETECT:** an area/signal offers the interaction; it does not move anything.
- **APPROACH:** actor moves via velocity + `move_and_slide()` or `NavigationAgent3D`.
- **ALIGN:** actor slows and faces the target; rotation is tweened, not snapped.
- **TRANSITION:** animation plus tween carry the actor/item to the slot.
- **ATTACH:** deferred reparent at the contact frame.
- **ACTIVE:** the slot owner drives the transform; actor AI is idle.
- **RELEASE / CANCEL:** reverse transition, restore collision and AI.

### Named slots

- A slot is a `Marker3D`, `BoneAttachment3D`, or plain `Node3D` on the target: `hand_r`, `hand_l`, `back`, `stand_point`, `item_socket`, `seat_driver`, `seat_passenger_1`.
- Slots live on the target's rig/vehicle, not on a swappable mesh. Cache them in `@onready var` containers keyed by `StringName`.
- Empty states such as `&"none"` for hand, item, passenger, or seat are explicit values, not missing nodes.

### Object state and affordances

- Do not write a bespoke script per prop. Give each interactive prop a small state vector: `location`, `contents`, `hygiene`, `active`, `holder`. Usability is derived from that state and from action preconditions, not from the prop's name.
- Classify props by affordance: `PICKUP`, `SOURCE`, `TOOL`, `STATION`, `CONSUMABLE`, `BARRIER`. The same grammar `APPROACH → GRASP → MOVE → USE → RELEASE` covers all of them.
- State changes are event-driven: triggers are release, contact, or completion signals, never elapsed time or proximity alone.
- Tasks are composed by chaining actions whose preconditions are satisfied by previous effects.

### Distance and hysteresis

Separate the radii; never use a few-centimeter trigger to snap an actor into place.

| Radius | Typical value | Purpose |
|---|---:|---|
| Detect | 2.5–3.0 m | Offer the interaction |
| Approach stop | 1.0–1.2 m | Stand point near target |
| Transition start | 0.6–0.8 m | Begin animation/tween |
| Cancel | Detect + 0.5 m | Abort without flicker |

Hysteresis keeps state from oscillating when actors hover at a boundary.

### Timing and contact

- Tween position/rotation over 0.2–0.6 s with `Tween.EASE_IN_OUT`; blend `AnimationTree` states over 0.1–0.2 s.

  ```gdscript
  var t := create_tween()
  t.tween_property(self, "global_position", slot.global_position, 0.35) \
      .set_ease(Tween.EASE_IN_OUT)
  t.finished.connect(_on_attached, CONNECT_ONE_SHOT)
  ```

- Drive `ATTACH` from an animation method track or `animation_finished` at the contact frame, not from a timer polled in `_process()`.
- Avoid `await get_tree().create_timer(...)` inside hot loops; use signals.

### Physics and ownership

- Movement belongs in `_physics_process()` via velocity/`move_and_slide()`. Do not assign `global_position` there.
- `reparent()`, `add_child()`, and `remove_child()` use `call_deferred()`; collision `disabled` uses `set_deferred()` when called from physics callbacks.
- One active interaction per actor. A controller owns state and cleans it up on `exit_tree` or scene change.
- While `ACTIVE`, disable idle AI/navigation/processing and restore it on `RELEASE`/`CANCEL`.
- Use named methods or `CONNECT_ONE_SHOT` for interaction signals; avoid lambdas on long-lived emitters.
- Cancel must leave data consistent: ownership, inventory, and profile state change only after the transfer signal.

## Evidence discipline

- Read [evidence-and-assumption-control.md](references/evidence-and-assumption-control.md) before claiming that behavior exists, is implemented, is fixed, is faster, or is validated.
- Record material claims in [evidence-ledger-template.md](references/evidence-ledger-template.md) with claim, evidence, status, and next validation step.

## Validation checklist

- [ ] Slots are named nodes on the target rig; references cached, no `get_node()` in loops.
- [ ] Detect/approach/transition/cancel radii are separate, with hysteresis.
- [ ] No direct transform write in `_physics_process()`; tween or animation instead.
- [ ] Reparent and collision changes are deferred in physics callbacks.
- [ ] `ATTACH` happens at the animation contact frame, not by arbitrary timer.
- [ ] Idle AI is disabled during `ACTIVE` and restored on `RELEASE`.
- [ ] Cancel and `exit_tree` cleanup verified: no orphan refs or dangling state.
- [ ] Minimal diff: only the involved actors and slots were touched.

## Interaction guides

- Meeting, greeting, dialogue, and item exchange: `references/meeting-and-exchange.md`
- Hand-carrying characters or objects: `references/handcarry.md`
- Vehicles, mounts, seats, and dismount: `references/transportation.md`
- General prop classification, state, and multi-step tasks: `references/object-interaction-taxonomy.md`
- Rocks, stairs, low walls, walls, doors, rolling shutters, lifts, and "actor cannot pass" problems: `references/obstacles-and-traversal.md`
- Inanimate objects touching surfaces or other objects, and surface states — bounce, jolt, sound, VFX, slip, puddles, rivers, swamps, soft ground: `references/surface-and-material-response.md`
