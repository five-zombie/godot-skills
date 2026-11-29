# Shake and camera collision

Load when the camera clips geometry or contact events need physical feedback.

## Contact-driven shake

- Source: `contact_impulse` from the object contact resolver. Fields: `impulse`, `roughness`, `material_id`, `source_id`.
- Compute `amplitude = clampf(impulse * roughness * global_shake_scale, 0.0, max_amplitude)`.
- Duration scales with impulse but stays short (for example 0.08–0.25 s). Use decaying noise, not a sine wave.
- Apply to a child `ShakeOffset` node. The camera root's transform remains owned by the rig.
- Cooldown keyed by `source_id` prevents repeated resting contacts from becoming machine-gun shake.
- `global_shake_scale = 0.0` disables shake without branching every contact site.

## Camera collision

- Cast from the desired pivot toward the ideal camera position using a shape or ray sized to the camera near plane.
- On hit, place the camera at `hit_position - hit_normal * margin`.
- Pull-in smoothing: fast (for example 12/s). Push-out smoothing: slow (for example 4/s). This prevents pumping at corners.
- Query only camera-collision layers. Do not include the player's own collider.
- If no valid position is found, keep the last valid position and report it once instead of oscillating.
- Camera collision must never call `set_deferred()` on gameplay colliders or modify the player transform.

## Anti-jitter

- Smooth all parameters with `1.0 - exp(-k * delta)`, not fixed per-frame steps.
- Do not stack camera smoothing on top of physics interpolation for the same transform.
- Clamp jolt-derived offsets from surface response so rough ground reads as bumps, not teleporting.
- When the camera is focused and the actor is seated, reduce collision cast frequency on a slow timer rather than every frame.

## Checklist

- [ ] Shake derives from contact impulse + material and is clamped.
- [ ] Shake on child offset node with per-source cooldown and user scale.
- [ ] Camera collision pulls in fast, returns slowly, uses own layer mask.
- [ ] No valid position holds last valid; never moves the player.
- [ ] Delta-based smoothing; no double interpolation.
