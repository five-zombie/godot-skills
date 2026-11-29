# Framing and focus

Load when defining follow targets, interaction focus, and seat/carried camera modes.

## Follow mode

- Track a named slot on the character rig, not the raw root position, when the rig has an eye or head slot.
- Look-ahead is `velocity.normalized() * clampf(speed * k, 0.0, max_lookahead)`, smoothed with delta.
- Damping differs by axis: horizontal follows faster than vertical on rough ground, so jolt does not become camera bounce.
- Clamp the follow region to the level bounds so the view never shows outside the playable area.

## Focus mode

- Build the focus point from both participants: `midpoint = lerp(actor_pos, prop_pos, weight)`, where weight favors the actor who initiates the interaction.
- Frame both with a margin derived from their bounding radii. Widen the camera gradually; do not jump zoom.
- Focus ends on the release signal and returns through the same blend used to enter.
- While focused, suppress look-ahead so the frame stays stable during precise hand-offs.

## Seat and carried modes

- `SEAT` uses the vehicle's camera slot from the transportation reference. The vehicle owns the transform; the camera reads it.
- `CARRY` / `HELD` uses the carrier's frame. The carried actor's own camera processing is disabled to avoid duplicate targets.
- On release, choose the mode from the new interaction state rather than remembering the old one blindly.

## Mode transitions

- Each mode exposes `enter()`, `update(delta)`, and `exit()`. Blend weights are driven by one transition parameter.
- Cancel during a transition returns to the last stable mode; it does not snap to `FOLLOW` mid-blend.
- Do not change mode on proximity alone. Wait for `APPROACH` completion and the contact frame.

## Checklist

- [ ] Follow uses a rig slot with clamped, smoothed look-ahead.
- [ ] Focus uses a weighted midpoint and margin, returns via reverse blend.
- [ ] Seat/carried cameras read the owner slot; duplicate processing disabled.
- [ ] Mode changes require interaction state, not proximity.
