# Surface and object contact response

Load this file when a prop, vehicle, or thrown object touches a surface **or another object**, or when an actor enters a surface state (slip, puddle, river, swamp, soft ground). Decide jolt, bounce, sound, effects, traction, and buoyancy from profiles — never from object names.

## Two profiles and a contact matrix

**Surface profile:** `material` (rock, gravel, dirt, wood, metal, water, glass), `hardness`, `friction`, `roughness`, `bounciness`, `audio_set`, plus volume fields: `medium` (`SOLID`, `SOFT`, `FLUID`), `depth`, `flow`, `viscosity`, `buoyancy`, `absorption`, `audio_zone`.

**Object profile:** `mass`, `bounciness`, `impact_threshold`, `audio_set`, `effect_set`, `fragile`, plus `density`, `absorbent`, `float_threshold`.

The outcome comes from the **pair**, not from either side alone. Store profiles as `Resource` data and look them up by material id. Terrain classes are combinations of profile values, not hardcoded names.

## Response axes

| Axis | Derived from | Typical result |
|---|---|---|
| Motion / jolt | `roughness × speed`, suspension | rumble, wheel bounce, camera shake |
| Bounce | combined restitution of object + surface | bounce, thud, or no rebound |
| Sound | impact speed > threshold, material pair has audio | clink, thud, splash, or silence |
| VFX | surface material + impulse magnitude | dust, spark, splash, debris |
| Deformation | surface hardness vs object fragility | dent, shatter, or nothing |
| Traction | surface `friction` vs object grip | grip, skid, or near-zero steering |
| Medium effect | `medium`, `depth`, `flow`, `viscosity`, `density` | wade, float, sink, drift, drag |

"No sound" and "no effect" are valid outcomes: use an explicit `none` value in `audio_set` / `effect_set`, not a missing node.

## Rules

- Use one contact resolver for object–surface, object–object, and actor–object contacts. Read both profiles, compute impulse, then emit `contact_started` / `contact_impulse` with the data so audio, VFX, and gameplay can react independently.
- Do not scatter `if name == "rock"` or per-prop branches through the codebase.
- Vehicles on rough ground: apply small smoothed vertical offsets or suspension motion proportional to speed and roughness. Keep it in `_physics_process()`, clamp amplitude, and smooth the signal so it reads as bumps rather than flicker or teleporting.
- Thrown objects: bounce only when restitution and impact speed allow it. Below `impact_threshold`, produce no bounce, sound, or VFX.
- Add a short cooldown per contact so repeated micro-contacts do not create machine-gun audio or effect spam.
- Reuse audio players and pooled effect nodes; cache references in `@onready var`. Avoid allocation in the hot loop, consistent with `gdscript-performance-memory-cpu`.
- Collision layers/masks decide which contacts happen at all; see `obstacles-and-traversal.md`.

## Surface states and fluid volumes

Handle surface state separately from impact contact. A shallow puddle is an overlay with small `depth`; a river or sea is a fluid volume with `flow` and significant `depth`; a swamp adds high `viscosity` and suction; soft mud is a `SOFT` solid that sinks.

| Class | Profile combination | Actor response | Object response |
|---|---|---|---|
| Slippery solid | `SOLID`, low `friction` | reduced accel/brake, lateral skid, no instant stop | slides with low damping |
| Shallow puddle | `FLUID`, small `depth`, low `viscosity` | brief traction loss + splash, `wet` state | floats or sinks by `density`; absorbent objects become `wet` |
| River / sea | `FLUID`, large `depth`, non-zero `flow` | `WADING` → `SWIMMING`, current force, drag | buoyancy by displaced volume, drifts with `flow` |
| Swamp | `FLUID`, high `viscosity`, suction | slow wade, sink offset, high step-up cost | sinks, retrieval needs a reach/tool precondition |
| Soft mud | `SOFT`, moderate `depth` | sink offset, high drag, imprint | partial sink, no bounce |

### Rules for surface states

- Detect volumes with an `Area3D` / `Area2D` and read `depth` at the actor position. Do not branch on scene names such as "river" or "swamp".
- Use enter/exit hysteresis on depth (`enter_depth` > `exit_depth`) so shorelines do not flicker between `DRY`, `WADING`, and `SWIMMING`.
- Apply forces in `_physics_process()`: drag proportional to `viscosity × speed²`, buoyancy from displaced volume and density difference, current from `flow`, suction from `depth × viscosity`. Never resolve a medium by setting `global_position`.
- Slippery ground reduces acceleration, braking, and lateral grip. Velocity changes stay smooth; the actor slides rather than sticking or snapping.
- Fluid deeper than the wading threshold is non-walkable in navigation. Swimming uses a separate navigation layer or direct steering; stuck recovery must not try to push through fluid — see `godot-navigation-and-crowd-behavior`.
- On entry, emit `medium_entered(profile, depth)`; on exit, `medium_exited(previous_profile)`. Audio, VFX, animation, and inventory subscribe independently.
- An absorbent object entering fluid gains `wet` state as an inventory transaction via `call_deferred()`; non-absorbent objects keep state unchanged. `none` for wetness is explicit.
- Entry splash fires once above an impulse threshold with a per-source cooldown; continuous wading uses a loop driven by speed, not repeated one-shots.
- Animation states for wade/swim/slip come from `godot-character-animation-locomotion`; camera response to current or shake comes from `godot-camera-framing-and-feedback`.
- Cache volume and resolver references; no per-frame overlap queries or `get_node()` in hot loops.

## Object-to-object contacts

Both sides are movable, so also account for momentum transfer and damage to both objects.

- Give every rigid prop the same object profile: `material`, `mass`, `bounciness`, `impact_threshold`, `audio_set`, `effect_set`, `fragile`.
- Derive the response from the pair: combined restitution, combined audio/effect sets, and `damage = f(impulse, fragility, hardness)` applied to each side.
- Use mass ratio: a heavy object barely reacts while a light one is pushed or damaged. Do not give both sides identical response.
- Emit one event per contact pair with a cooldown keyed by `(a.id, b.id)`. Resting or stacking contacts produce no repeated sound or VFX.
- Apply state changes such as break, dent, or "dirty" from the contact signal via `call_deferred()` / `set_deferred()`; do not mutate physics state inside a physics callback.
- `none` for audio or effects remains a valid combined outcome.

Illustrative pairs: metal pan on metal stove → clang, no splash; glass bottle on ceramic plate → clink, possible shatter at high impulse; wooden crate on wooden crate → thud, dust, no bounce; cloth bag on anything → soft thud, no VFX.

## Illustration, not hardcoded cases

| Surface × Object | Bounce | Jolt | Sound | VFX |
|---|---|---|---|---|
| metal ball on rock | high | low | clink | spark |
| wooden crate on dirt | none | medium | thud | dust |
| glass on stone | low | low | shatter | debris |
| vehicle on gravel | n/a | high at speed | rumble | dust |
| object in fluid volume | none | low | splash | ripple |

These rows are examples of the matrix, not rules to copy per object. Medium classes follow the same principle: they are profile combinations, illustrated above, not names to branch on.

## Checklist

- [ ] Surfaces and objects have material and volume profiles; no per-name branching.
- [ ] Object–object contacts use the same resolver with mass ratio and damage on both sides.
- [ ] Response derives from the pair: restitution, friction, roughness, impulse.
- [ ] Thresholds and cooldowns prevent sound/VFX spam.
- [ ] `none` is explicit for audio, effects, and wetness.
- [ ] Vehicle jolt uses smoothed physics-space motion, not root teleport.
- [ ] Slippery ground reduces grip smoothly; no instant stop or snap.
- [ ] Fluid volumes use depth with enter/exit hysteresis; forces applied in `_physics_process()`, no teleport.
- [ ] Deep fluid is non-walkable in navigation; stuck recovery never pushes through it.
- [ ] Absorbent objects gain `wet` state via deferred inventory transaction.
- [ ] Audio/VFX nodes are cached or pooled; no hot-loop allocation.
- [ ] Contact and medium signals carry data for other systems.
