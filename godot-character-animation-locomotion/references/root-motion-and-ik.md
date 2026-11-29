# Root motion and IK

Load when deciding who owns the character transform and when placing hands or feet on targets.

## Choose one transform source

- **Code-driven:** `CharacterBody` velocity + `move_and_slide()` in `_physics_process()`; animations are in place. Use this for responsive gameplay and interaction-heavy scenes.
- **Root motion:** extract the animation's root transform and apply it once per frame; code only resolves collisions. Use this for cinematic or authored movement.
- Never mix both in the same frame. If both are enabled, the character will stutter or drift.

## Applying root motion safely

- Read the extracted transform once per frame and apply it as a delta, not as an absolute set from two systems.
- Resolve collisions after applying motion; do not overwrite the result with an animation sample later in the frame.
- Disable root motion during `SEATED`, `CARRY`, or `HELD` states, where the slot owner drives the transform.

## Hand IK

- Target is a cached named slot: `hand_r`, `carry_socket`, or `item_socket`.
- Enable reach IK only during `REACH`, `CARRY`, and `USE` states; disable during locomotion to avoid arm stiffness.
- Clamp reach length. If the target is too far, move the actor closer instead of stretching the limb.
- Hand-off and mount contact frames come from the interaction skill; IK should snap to the target at that frame.

## Foot IK

- Targets are floor contact points under each foot. Clamp to a small vertical and horizontal range.
- Blend IK weight in and out with delta smoothing; jumping from 0 to 1 causes foot pop.
- Disable foot IK in air, seated, or carried states.
- On rough ground, combine with the surface-response skill's jolt data; do not let IK fight suspension motion.

## Checklist

- [ ] One transform source per state; root motion disabled when a slot owns the actor.
- [ ] Root motion applied once and collisions resolved after it.
- [ ] Hand IK targets cached, clamped, and active only during interaction states.
- [ ] Foot IK weight smoothed and disabled in air/seated/carried states.
