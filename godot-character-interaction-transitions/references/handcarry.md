# Hand carry (characters or objects)

Load this file for picking up, carrying, setting down, and dropping an actor or object.

## Pickup

- The carrier exposes a `hand_r` or `back` slot; the carried actor/object exposes a matching `carry_socket`.
- Before pickup: approach the carrier's stand point, align to the carried actor's facing, then play the reach animation.
- At the contact frame: disable the carried actor's collision with `set_deferred`, then `reparent.call_deferred(carry_slot, true)` and tween into the exact slot transform over 0.2–0.4 s.
- Size and weight must match: a small actor must not be forced into a slot built for a large one. Use a preset or an explicit scale rule, and keep proportions consistent with `godot-modular-character-customization`.
- Never write the carried actor's `global_position` inside `_physics_process()`.

## Carry

- The carried actor's AI/physics processing is disabled while `ACTIVE`; the carrier drives the transform.
- Adjust collision layer/mask to avoid ghost collisions with the carrier's limbs. Do not leave collision permanently disabled if the object must later rest on the ground.
- If the carrier takes damage, enters a cutscene, or is destroyed, run `RELEASE` with a safe drop animation instead of orphaning the child.
- One carried actor per slot; "not carrying" is an explicit state.

## Set down and drop

- Reverse the transition: tween to `drop_point`, then `reparent.call_deferred(scene_root, true)`, re-enable collision via `set_deferred`, and restore AI.
- A drop includes a small arc and landing settle; no instant ground snap.
- Verify the drop point is clear before release, similar to vehicle dismount clearance.

## Checklist

- [ ] Slot pair defined on both sides; presets or scale rules match.
- [ ] Collision changes deferred; AI disabled during carry and restored after.
- [ ] Contact frame drives attach; drop uses a reverse tween with an arc.
- [ ] Cancel/damage path releases safely without orphan nodes.
