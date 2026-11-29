# Obstacles and traversal

Load this file when an actor cannot pass a rock, stair, low wall, wall, door, rolling shutter, or lift, or when a moving barrier crushes or strands an actor. This is a traversal and state problem, not an animation problem.

## Root causes

- A `StaticBody3D` / `StaticBody2D` with a full-height collider for a small prop.
- Player collision layer/mask overlapping every prop, so decorative objects become walls.
- No step-up or floor snap: a small ledge behaves like a vertical wall.
- Navmesh baked with temporary obstacles treated as permanent walls.
- Movable rocks implemented as static bodies with no push behavior.
- A door collider that does not change with door state, or a nav obstacle left behind after it opens.
- A shutter that opens visually but keeps a full-height collider, so clearance never exists.
- A lift that reparents the actor with an absolute position instead of carrying it by transform delta.
- Trying to fix passage by teleporting the actor past the obstacle. That is forbidden by the interaction contract.

## Obstacle classes

| Class | Behavior |
|---|---|
| `DECOR` | Visual only; no collision with actor |
| `LOW` | Step over via step-up/floor snap (about 0.3–0.4 m) |
| `PUSHABLE` | `RigidBody` with mass; push on contact |
| `BLOCKING` | Genuinely large; navigate around |
| `TRAVERSABLE` | Stairs, ramps, ladders — dedicated volumes/slots |
| `BARRIER` | Static wall or boundary; permanent `BLOCKING`, never removed |
| `OPERABLE` | Door or rolling shutter: collider follows an explicit state machine |
| `CARRIER` | Lift or moving platform: owns a slot and carries occupants by transform delta |

## Rules for props and terrain

- Assign collision layers/masks deliberately. Actor collides with `BARRIER`, `BLOCKING`, walkable floors, and active `OPERABLE` colliders — not with `DECOR`; `PUSHABLE` responds to contact instead of blocking.
- For `CharacterBody3D`, configure `floor_snap_length`, `floor_max_angle`, and safe margins. Step up small ledges with a short raycast before `move_and_slide()`. For 2D, use floor snap and a small step height.
- Use `NavigationObstacle3D` / `NavigationObstacle2D` with an agent radius for temporary blockers. Do not rebake the whole navmesh at runtime for one rock.
- Stairs and ladders use a `traversal` slot plus a short transition; they are not generic collisions to be removed.
- A rock slightly too big to step over gets a `kick/push` interaction: `APPROACH → CONTACT → APPLY_FORCE → RECOVER`.
- Never disable all collision to "fix" movement; adjust the class and layers instead.
- Keep physics movement in `_physics_process()`; do not assign `global_position` to bypass a block.

## Rules for operable barriers

- A door or shutter has states: `CLOSED`, `LOCKED`, `OPENING`, `OPEN`, `CLOSING`. The collider and the navigation obstacle follow the same state; toggle `CollisionShape.disabled` with `set_deferred()` and add/remove the `NavigationObstacle` on the same state change.
- Unlocking uses `requires` from inventory or quest data. A failed precondition emits `locked(reason)` and produces no animation or state change.
- A hinged door's collider follows the panel rotation. Before `CLOSING`, check the sweep area with an `Area3D`; if an actor occupies it, hold `OPEN` and retry. Never close through an actor.
- A rolling shutter's collider tracks the panel bottom. Passage is allowed only when measured clearance exceeds actor height; do not use animation progress as the clearance test. A partially open shutter is still a barrier.
- Gate `OPERABLE` state by slot claim: one actor operates, others wait on their claimed queue slots. Two actors must not toggle the same door in one frame — see `godot-navigation-and-crowd-behavior`.
- Cancel during `OPENING`/`CLOSING` reverses to the last stable state; it does not snap the panel to an endpoint.
- Emit `barrier_state_changed(id, from, to)` so navigation, camera, audio, and quest systems react to one signal rather than polling the panel.

## Rules for carriers and lifts

- A `CARRIER` owns a named slot (`platform_0`, `seat_0`). Occupants enter `RIDING` on the contact frame, then move by the platform's per-frame transform delta in `_physics_process()`.
- Apply the same delta to every occupant; do not reparent with an absolute `global_position`. Reparenting, if needed, uses `call_deferred()` after the delta is applied.
- While `RIDING`, suppress the occupant's own locomotion input and navigation agent. Restore them on exit. Camera follows the carrier slot — see `godot-camera-framing-and-feedback`.
- Keep floor snap active so a lift starting or stopping does not make the actor fall or pop. Clamp platform acceleration so it reads as motion, not a jolt.
- A lift with doors uses ordered phases: `ARRIVE → OPEN → DWELL → CLOSE → DEPART`. Doors open only at a floor with alignment within tolerance; an occlusion check blocks `CLOSE` and `DEPART`.
- Navigation treats the shaft as non-walkable and uses a dynamic link or navigation layer for the lift. If the carrier is unavailable, agents repath to another route rather than walking into the shaft.
- Animation uses a `RIDING` / `IDLE` blend, not a walk cycle; see `godot-character-animation-locomotion`.

## Debugging order

1. Inspect the prop's collider size and layer/mask.
2. Check actor step height and floor snap.
3. Check navmesh obstacle settings and agent radius.
4. Check whether a movable rock is incorrectly static.
5. For doors and shutters, verify collider and nav obstacle follow state, and that clearance is measured.
6. For lifts, verify occupants move by transform delta, locomotion is suppressed, and doors obey phase order.
7. Verify no script teleports the actor around the obstacle.

## Checklist

- [ ] Each obstacle has an explicit class: `DECOR`, `LOW`, `PUSHABLE`, `BLOCKING`, `TRAVERSABLE`, `BARRIER`, `OPERABLE`, or `CARRIER`.
- [ ] Collision layers/masks match the class; decor does not block the actor.
- [ ] Step-up and floor snap are configured; small ledges are passable.
- [ ] Temporary obstacles use `NavigationObstacle`, not a permanent rebake.
- [ ] Pushable rocks are rigid bodies and respond to contact.
- [ ] Door/shutter collider and nav obstacle toggle together with state; `set_deferred()` used.
- [ ] Locked barriers use `requires`; failure emits a reason with no animation.
- [ ] Sweep and clearance are measured, never assumed from animation progress.
- [ ] Lift carries occupants by transform delta; no absolute-position reparent during motion.
- [ ] Barrier state changes emit one signal; no per-frame polling.
- [ ] No teleport is used to bypass an obstacle.
