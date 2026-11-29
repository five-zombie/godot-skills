# 3D voxel and poly variant

Load this file when working with `Skeleton3D`, voxel chunks, skinned meshes, skin weights, or LOD. Both sub-variants share one skeleton and the slot contract in `SKILL.md`.

## Common 3D rig

- One `Skeleton3D` per character. Voxel chunks and poly meshes bind to it with the same bone names and roll.
- Use `BoneAttachment3D` for accessories that do not need skinning, such as hats and glasses.
- A part never introduces its own skeleton or duplicate bones.

## Voxel path

- `body_type` is a voxel dimension preset: torso width/depth, leg thickness, and foot last. Generate every chunk from the same preset ID.
- Align chunk seams to bone joints. Hide internal faces at the neck, waist, and ankle with a cap layer or a shared voxel grid.
- Use material slots or a small palette texture. Vary per-voxel color through vertex color or instance uniforms, not per-voxel material duplication.
- Cache generated chunk meshes as `Resource`. Rebuild only the slot that changed, never all parts on every profile change.
- Define a coarse LOD per slot. LOD swaps must keep the same skeleton binding and must not happen mid-frame in a way that breaks continuity.

## Poly path

- Parts are skinned meshes bound to the shared skeleton, with matching UV and material slots.
- `body_type` is a mesh set (`slim`, `proportional`, `chubby`), not a non-uniform scale of one mesh. Scaling breaks skin weights and joint proportions.
- Neck-cut height and collar coverage must match across torso, head, hair, and hat meshes. Route all variants over one shared cap mesh.
- Shoes: each body preset defines a foot-bone offset and shoe last. "No shoes" keeps the foot geometry present and correctly weighted; it is a mesh state, not a deleted mesh.
- Leg thickness and muscle volume must follow the same preset as the torso so the legs read as belonging to that body.
- Material color variants go through material slots and shader instance uniforms. Use `material.duplicate()` only when batching analysis justifies it; see `gdscript-performance-memory-cpu`.
- After each swap, check for unweighted vertices, double-binding at joints, and clipping when joints rotate.

## Performance handoff

- Keep profile and generation data in `Resource`/`RefCounted` on the main thread.
- Profile first. Only consider `gdext-rust-performance-migration` if voxel/mesh generation produces a measured > 2–3 ms/frame spike after the usual caching rules are applied.

## 3D checklist

- [ ] One `Skeleton3D`; bone names and roll match across parts; no part-owned rig.
- [ ] `body_type` drives torso, leg volume, and shoes together; no cross-preset mixing without a rescale rule.
- [ ] Neck/collar/hat caps align; skin tone and materials come from one shared source.
- [ ] Voxel chunks are cached per slot; only the changed slot rebuilds; LOD keeps the same binding.
- [ ] Poly meshes are weighted to the same bones; no unweighted or double-bound vertices; barefoot keeps foot geometry.
- [ ] Accessories attach to slot bones via `BoneAttachment3D`, not to a swappable mesh.
- [ ] Material variants use slots/instance uniforms; no needless `material.duplicate()`.
