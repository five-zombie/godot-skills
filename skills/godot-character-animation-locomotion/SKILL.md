---
name: godot-character-animation-locomotion
description: Rules for coherent character animation and locomotion in Godot 4.4+ — AnimationTree state machines, blend layers, root motion versus code-driven movement, foot and hand IK, interaction contact frames, and anti-jitter smoothing. Use this skill when setting up or debugging locomotion blends, mounting, carrying, sitting, idle transitions, or animation that feels snappy, floaty, or out of sync with physics.
metadata:
  short-description: "Keep animation, IK, and locomotion in sync with physics"
---

# Godot Character Animation & Locomotion

## Purpose and scope discipline

- Keep movement, interaction, and idle animation coherent without jitter or transform fights.
- Target version: Godot 4.4+.
- Use when configuring `AnimationTree`, locomotion blends, root motion, IK targets, or animation-driven interaction transitions.
- Core principle: **one source of truth for the transform.** Either animation drives it or code drives it, never both in the same frame.
- Minimal diff: adjust the parameters and states involved. Do not rebuild unrelated animation graphs.
- Related skills: `godot-character-interaction-transitions` for contact frames and slots, `godot-modular-character-customization` for named rig slots, `gdscript-performance-memory-cpu` for physics and deferred-call discipline.

## Shared rules

### One tree, layered parameters

- Use one `AnimationTree` per character. Drive named parameters from a small state variable, not from scattered `if` checks in `_process()`.
- Layers: base locomotion, upper-body overlay (carry, gesture), face/accessory. Use blend masks so a carry animation does not twist the legs.
- Blend times: 0.1–0.2 s for locomotion, 0.15–0.3 s for interactions. Snap only at intentional impact frames.

### State-driven transitions

- Map the interaction FSM to animation states: `IDLE`, `WALK`, `RUN`, `TURN`, `MOUNT`, `CARRY`, `SIT`, `HIT`, `DISMOUNT`, plus medium states `WADE`, `SWIM`, `SLIP` driven by the surface profiles in `godot-character-interaction-transitions`.
- Trigger transitions from signals or state changes instead of per-frame condition chains.
- Use animation method tracks or `animation_finished` for contact frames so animation stays in sync with the interaction `ATTACH` step.

### Root motion vs code-driven movement

- Pick one source:
  - Root motion: extract and apply the animation's root transform once per frame; code handles collision response only.
  - Code-driven: keep animations in place and move with `CharacterBody` velocity.
- Never write `global_position` from both animation and code in the same frame.
- Smooth blend parameters with delta-based interpolation, not frame counts.

### IK and slots

- Foot and hand IK targets are named slots from the character rig. Cache them in `@onready var`.
- Hand IK follows `hand_r` / `carry_socket`; foot IK follows floor contact points. Clamp reach to avoid stretched limbs.
- Disable IK during transitions where it would fight the authored animation, then re-enable after `ATTACH`.

### Physics and hygiene

- Movement belongs in `_physics_process()`; reparent and collision changes use `call_deferred()` / `set_deferred()`.
- No `get_node()` or `$Path` in loops. Disable idle animation processing when an actor is seated or carried, and restore it on release.

## Evidence discipline

- Read [evidence-and-assumption-control.md](references/evidence-and-assumption-control.md) before claiming that behavior exists, is implemented, is fixed, is faster, or is validated.
- Record material claims in [evidence-ledger-template.md](references/evidence-ledger-template.md) with claim, evidence, status, and next validation step.

## Validation checklist

- [ ] One tree with layered parameters; no scattered per-frame condition chains.
- [ ] Blend times defined; impact snaps are intentional.
- [ ] Single transform source: root motion or code, not both.
- [ ] IK targets are cached named slots with clamped reach.
- [ ] Contact frames synchronized with interaction `ATTACH` signals.
- [ ] Physics/deferred rules respected; no hot-loop node lookup.
- [ ] Minimal diff: only the involved states and parameters changed.

## Guides

- `references/animation-tree-and-blending.md`
- `references/root-motion-and-ik.md`
- `references/locomotion-polish.md`
