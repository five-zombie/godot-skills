---
name: godot-modular-character-customization
description: Rules for building modular, swappable characters in Godot 4.4+ — hair styles, face tones, glasses/hats, clothing, body types, pants and shoes with consistent proportions and bone continuity. Use this skill when designing character customization systems, swapping outfits or body parts, fixing neck or joint seams, matching legs and shoes to a body preset, or unifying skeletons and rigs. Covers two variants — 2D pixel art and 3D voxel or polygon characters.
metadata:
  short-description: "Build swappable 2D and 3D characters with named rig slots"
---

# Godot Modular Character Customization (2D & 3D)

## Purpose and scope discipline

- Build a swappable character where every part obeys one contract: named slots, matching proportions, shared color/material rules, and a single canonical rig.
- Target version: Godot 4.4+.
- Core principle: **a variant is a data preset, not a new rig.** Do not fix a proportion problem by attaching a differently scaled rig unless an explicit retarget/rescale rule exists.
- Minimal diff: touch only the variant and slot being changed. Do not refactor unrelated rigs, art sets, or animation timelines.
- Related skills: use `gdscript-performance-memory-cpu` for cached node references, `Resource`/`RefCounted` data, material duplication, and avoiding per-frame work. Use `godot-character-interaction-transitions` when those slots are used for meeting, exchange, handcarry, or vehicle mounting. Use `godot-character-animation-locomotion` for AnimationTree blends and IK on those slots. Use `godot-inventory-and-recipe-state` when equipped items are stored as data. Use `gdext-rust-performance-migration` only if part generation becomes a profiler-proven bottleneck.

## Pick a variant first

| Aspect | 2D pixel art | 3D voxel | 3D poly |
|---|---|---|---|
| Rig | `Skeleton2D` / `Bone2D`, or slot markers | `Skeleton3D` + `BoneAttachment3D` | `Skeleton3D` + skin weights |
| Part | Atlas sprite layer | Cached voxel chunk mesh | Skinned mesh |
| Color | Shared palette / palette swap | Material slots + per-voxel color | Material slots + instance uniforms |
| Main failure | Pixel seams, sub-pixel shimmer | Chunk seams, rebuild spikes | Skin-weight gaps, clipping |

Choose one column before applying rules. Do not mix 2D and 3D rules in the same system.

- 2D pixel art: read `references/2d-pixel-art.md`.
- 3D voxel and polygon: read `references/3d-voxel-poly.md`.

## Shared rules (both variants)

### 1. One canonical rig and bone continuity

- Define one skeleton per character. Parts bind to it; no part owns a competing skeleton.
- Slots are named and fixed: `head`, `neck`, `torso`, `pelvis`, `arm_l/r`, `hand_l/r`, `leg_l/r`, `foot_l/r`. Attach accessories to slot bones/markers, never to scene paths that may be re-parented.
- Bone names, orientation, and roll must be identical across every part that binds to the rig. A new part binds to existing bones; it does not introduce duplicate bones.
- After every swap, validate the bind pose: no detached joints, no orphan or duplicate bones, and no gap at the neck, wrist, or ankle.
- Separate rig lifecycle from data lifecycle: changing `hair_id` must not rebuild the skeleton.

### 2. CharacterProfile is data

- Store selections in a `Resource` (or lightweight `RefCounted` for simple 2D): `body_type`, `skin_tone`, `hair_id`, `accessory_ids`, `outfit_id`, `pants_id`, `shoe_id`.
- `body_type` is the master preset. Torso width, leg thickness, muscle volume, and shoe last are derived from it.
- Never combine a part authored for `slim` with a `chubby` torso without an explicit rescale/retarget rule. Leg volume must read as belonging to the same body as the torso.
- "No shoes", "no hat", and "no glasses" are explicit values such as `&"none"`, not missing nodes. Offsets stay intact so the bare foot still lines up with the ankle.

### 3. Seams, coverage, and layering

- Head/neck: every torso defines one neck-cut height; every head, hair style, and hat covers or caps that same height. Skin tone comes from one shared source so the face and neck never differ.
- Hair style and hair color are independent axes: one selects geometry/frames, the other selects a palette/material index.
- Accessory anchors live on the skeleton, not on a sprite or mesh that may be swapped. Equip/unequip is a state change, not a re-parent every frame.
- Define draw order (2D `z_index`) or depth/render priority (3D) in one table. Keep back hair, body, neck, face, front hair, glasses, and hat in a consistent order to avoid flicker or z-fighting.

### 4. Swapping and validation

- Swap on state change through a single method such as `set_profile()`. Hide the old part and show the new one; do not toggle `visible` inside `_process()`.
- Cache part references in `@onready var` containers keyed by slot, for example `Dictionary[StringName, Node]`. Avoid `get_node()` or `$Path` in loops.
- Use named methods or `CONNECT_ONE_SHOT` for swap signals instead of lambdas on long-lived emitters.
- Reuse materials, atlases, and meshes across instances. Duplicate a material only when profiling justifies it.
- Keep generation and profile data as `Resource`/`RefCounted`; hand off to Rust only for a measured bottleneck.

## Shared validation checklist

- [ ] One canonical rig; no duplicate or orphan bones after any swap.
- [ ] All parts bind to the same named slots; bone names and orientation match.
- [ ] `body_type` drives torso, legs, and shoes together; no cross-preset mixing without a rescale rule.
- [ ] Neck/collar/hair/hat coverage matches at the cut line; skin tone has one shared source.
- [ ] "None" states are explicit and preserve foot/accessory offsets.
- [ ] Swaps happen on state change, not per frame; node references are cached.
- [ ] Material/atlas variants are reused; no unnecessary `material.duplicate()`.
- [ ] Minimal diff: only the changed variant and slot were touched.
## Evidence discipline

- Read [evidence-and-assumption-control.md](references/evidence-and-assumption-control.md) before claiming that behavior exists, is implemented, is fixed, is faster, or is validated.
- Record material claims in [evidence-ledger-template.md](references/evidence-ledger-template.md) with claim, evidence, status, and next validation step.

