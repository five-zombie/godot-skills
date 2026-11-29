# Vehicle collisions and recovery

Load when transports leave lanes, clip through each other, or collide without a believable outcome.

## Lane keeping

- Steer toward the corridor `centerline` at a look-ahead distance scaled by speed. Compute lateral error from the closest centerline point.
- Within tolerance, apply a gentle lateral correction. Beyond threshold, enter `OFF_LANE`.
- `OFF_LANE` recovery order: reduce speed → steer back toward centerline → pull into a declared `SHOULDER` slot → stop and report `OFF_LANE` if none is available.
- Never reset the transform to the centerline. The recovery must be visible as driving, not teleporting.
- Keep physics movement in `_physics_process()`; cache the corridor and centerline reference.

## Following and junction behavior

- Follow the leader's distance band with hysteresis from the navigation skill. Do not steer into the leader's collider.
- At a junction, use the claimed slot as the target. Right-of-way resolves order; separation alone does not.
- Yield to a permitted lane obstruction: slow, then stop before the obstruction footprint if the lane cannot be shared.

## Vehicle-to-vehicle contact

- Use one contact resolver for all pairs. Inputs: relative impulse, mass ratio, combined restitution, and material profiles from the interaction skill's surface-response reference.
- Outputs: bounce or stop, damage on each side, `contact_impulse` event, and optional audio/VFX. Mass ratio means a heavy vehicle barely reacts while a light one is pushed or damaged.
- If a collision is detected before contact and no slot is available, emergency brake. Do not disable collision or clip through geometry.
- Cooldown keyed by `(vehicle_a.id, vehicle_b.id)` prevents repeated damage from resting contact.
- Apply state changes such as `DISABLED` or `PULL_OVER` via `call_deferred()` / `set_deferred()`; do not mutate physics state inside a physics callback.

## Recovery after contact

1. Clear junction and lane claims held by both vehicles.
2. Move disabled vehicles to `SHOULDER` by the normal reserve sequence if they must leave the lane.
3. Restore traffic flow by releasing slots on `occupancy_changed`, not by a timer guess.
4. Emit `vehicle_disabled(id, reason)` so navigation, camera, and quest systems can react.

## Checklist

- [ ] Lane error uses centerline look-ahead and smooth correction.
- [ ] `OFF_LANE` escalates by braking, steering back, pulling over, then stopping.
- [ ] Junction slots ordered by right-of-way; following uses distance bands.
- [ ] Vehicle contacts use the shared impulse resolver with mass ratio and cooldown.
- [ ] Emergency brake replaces collision disabling or clipping.
- [ ] Post-contact cleanup releases claims and uses deferred state changes.
