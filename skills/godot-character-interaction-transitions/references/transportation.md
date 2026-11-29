# Transportation (ride, mount, dismount)

Load this file for vehicles, mounts, seats, and multiple passengers.

## Mount

- The vehicle exposes named seats (`seat_driver`, `seat_passenger_1`, and so on) as `Marker3D` or `BoneAttachment3D` on the vehicle rig.
- The character approaches a `stand_point` near the seat, aligns to the vehicle facing, plays the mount animation, then tweens into the seat over 0.3–0.5 s.
- At the contact frame: `reparent.call_deferred(seat, true)` and adjust collision layer/mask so the character does not collide with the vehicle it sits on.
- Disable the character's AI/navigation/physics while `SEATED`; the vehicle drives the transform.
- This replaces the "few centimeters and teleport behind" behavior: detection, stand point, and seat slot are three different positions.

## Riding

- The character follows the seat slot; no per-frame position assignment from script.
- If the vehicle has suspension or bob, attach to a bone/marker that moves with it so the character does not jitter.
- Each passenger uses a distinct slot; never reuse one slot for two actors.
- "No passenger" is an explicit state value, not a missing node.

## Dismount

- Check exit clearance with a raycast or area query beside the vehicle. If blocked, try the next side or delay.
- Reverse tween to `exit_point`, then `reparent.call_deferred(scene_root, true)`, restore collision and AI.
- At high speed, either disallow dismount or add a braking/settle state; do not pop out at speed.
- Restore collision with `set_deferred` when called from a physics callback.

## Checklist

- [ ] Seats are named slots on the vehicle rig; one actor per slot.
- [ ] Mount uses approach → align → tween → deferred reparent; collision adjusted.
- [ ] AI disabled while seated; character follows the seat transform, not manual position writes.
- [ ] Dismount checks clearance and restores collision/AI; no instant ground snap.
