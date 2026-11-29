---
name: godot-camera-framing-and-feedback
description: Rules for gameplay camera framing and feedback in Godot 4.4+ — focus targets during interactions, follow seats and carried actors, collision-aware camera placement, bounded shake from contact impulses, and avoiding transform fights with physics interpolation. Use this skill when the camera clips walls, jerks during interactions, shakes like teleporting, or when focus changes cause pop instead of a smooth transition.
metadata:
  short-description: "Frame interactions and drive bounded camera feedback in Godot"
---

# Godot Camera Framing & Feedback

## Purpose and scope discipline

- Keep the view readable during locomotion, interactions, and contact events without clipping or jitter.
- Target version: Godot 4.4+.
- Use for follow cameras, interaction focus, seated/vehicle cameras, camera collision, and shake.
- Core principle: **the camera reacts to game events; it never owns gameplay state.** Camera motion is derived from signals and profiles, not from per-frame guesses about what the player is doing.
- Minimal diff: adjust the involved camera parameters and profile values; do not rewrite unrelated camera rigs.
- Related skills: `godot-character-interaction-transitions` for focus targets and contact signals, `godot-character-animation-locomotion` for transform-source discipline, `godot-world-occupancy-and-traffic-lanes` for vehicle follow slots and crash feedback, `gdscript-performance-memory-cpu` for cached refs and delta-based smoothing.

## Shared rules

### One rig, explicit modes

- One active camera with named modes: `FOLLOW`, `FOCUS`, `SEAT`, `OVERVIEW`.
- Mode changes come from interaction state signals. Each mode defines its own target, offset, damping, and whether collision is applied.
- Blend between modes with a short transition (0.2–0.5 s); avoid instant cuts except on authored cinematic beats.

### Framing and focus

- `FOLLOW` tracks a cached target slot with look-ahead based on velocity, clamped to a small range.
- `FOCUS` frames the interaction pair: actor plus prop or second actor. Compute a weighted midpoint and widen the frustum only as much as needed.
- Restore `FOLLOW` through the reverse blend on release, not a snap back.
- Do not change camera mode while the interaction is mid-`APPROACH`; wait for the contact frame.

### Collision-aware placement

- Raycast or shape-cast from the desired pivot to the ideal camera position. Pull the camera in to the first hit with a small margin.
- Smooth the pull-in more than the push-out: fast intrusion avoidance, slow return, so the camera does not pump at corners.
- Never let camera collision move the player character or change physics state.
- If the camera cannot find a valid position, hold the last valid one rather than snapping through geometry.

### Feedback and shake

- Shake is driven by contact impulses from the surface/object contact resolver, not by object names.
- Use amplitude and duration derived from `impulse × material roughness`, clamped. Use decaying noise with a short lifetime.
- Add a per-source cooldown so repeated micro-contacts do not create machine-gun shake.
- Shake applies to a child offset node, never to the camera root that other systems read as the transform source.
- Provide a user shake scale setting; `0` disables it cleanly.

### Performance and hygiene

- Cache camera, target, and raycast references in `@onready var`. No `get_node()` in `_process()`.
- Use delta-based exponential smoothing, not frame counts.
- If physics interpolation is enabled, do not also interpolate the camera transform from a second system.
- Disable focus/collision work when no valid target exists and restore on release.

## Evidence discipline

- Read [evidence-and-assumption-control.md](references/evidence-and-assumption-control.md) before claiming that behavior exists, is implemented, is fixed, is faster, or is validated.
- Record material claims in [evidence-ledger-template.md](references/evidence-ledger-template.md) with claim, evidence, status, and next validation step.

## Validation checklist

- [ ] One camera with named modes; mode changes come from interaction signals.
- [ ] Focus frames the pair with a weighted midpoint and smooth reverse transition.
- [ ] Camera collision pulls in fast, returns slowly, never moves the player.
- [ ] Shake derived from contact impulse and material, clamped and cooldown-limited.
- [ ] Shake on child offset node; camera root stays single-source.
- [ ] Cached refs, delta smoothing, no double interpolation.
- [ ] Minimal diff: only involved modes and profiles changed.

## Guides

- `references/framing-and-focus.md`
- `references/shake-and-camera-collision.md`
