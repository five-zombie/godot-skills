---
name: godot-world-occupancy-and-traffic-lanes
description: Rules for placing and moving objects in shared road space in Godot 4.4+ — world occupancy classes, lane and junction contracts, unattended props, connectivity gap detection, clearance-checked spawns, vehicle lane keeping, right-of-way slots, and vehicle-to-vehicle collision recovery. Use this skill when props block roads, junctions have missing navmesh or collider gaps, vehicles leave lanes, objects spawn into traffic, or transports collide unexpectedly.
metadata:
  short-description: "Make roads, lanes, props, and vehicles obey one occupancy contract"
---

# Godot World Occupancy & Traffic Lanes

## Purpose and scope discipline

- Fix road-space bugs with a shared placement contract, not with per-object patches such as `if name == "pole"` or `global_position = safe_point`.
- Target version: Godot 4.4+.
- Use for fixtures in lanes, junction gaps, unattended carts or motorcycles, vehicles leaving lanes, sudden spawns, and vehicle-to-vehicle collisions.
- Core invariant: **nothing occupies a lane unless it is declared, navigation-visible, and either attended or explicitly permitted to be unattended.** When this holds, the listed failures cannot occur silently.
- Minimal diff: change the occupancy entry, corridor, or spawn slot involved. Do not rewrite the whole level or disable collision globally.
- Related skills: `godot-navigation-and-crowd-behavior` for agents and queues, `godot-character-interaction-transitions` for obstacle classes and push interactions, `godot-camera-framing-and-feedback` for vehicle follow, `godot-multiplayer-interaction-authority` when occupancy crosses peers, `gdscript-performance-memory-cpu` for cached refs and query discipline.

## The single invariant

Ask three questions of every entity in road space:

1. **What is it?** `occupancy_class`: `FIXTURE`, `PROP`, `AGENT`, `SPAWN_SLOT`, or `DECOR`.
2. **Which corridor owns that space?** `corridor_id` plus `placement`: `IN_LANE`, `SHOULDER`, or `OFF_ROAD`.
3. **Is it allowed there now?** `attended` plus `owner_id`, or an explicit `unattended_permit`.

An entry is invalid when `placement == IN_LANE` and any of these is true: no `corridor_id`, no navigation representation, `attended == false` with no permit, or no registered footprint. Invalid placement is rejected at spawn or reported by preflight — it is never repaired with a teleport.

## Occupancy classes

| Class | Meaning | Navigation | Collision | Typical example |
|---|---|---|---|---|
| `FIXTURE` | Permanent static structure | blocking or lane rerouted around it | active permanently | utility pole, wall, pillar |
| `PROP` | Movable object with optional owner | `NavigationObstacle` when in lane | active; pushable if allowed | cart, parked motorcycle, crate |
| `AGENT` | Moving actor or vehicle | navigation agent with lane centerline | active | car, motorbike, pedestrian |
| `SPAWN_SLOT` | Reserved empty volume | reserved, not walkable until released | clearance queried before use | spawn point, parking bay |
| `DECOR` | Visual only | ignored | none | signage, foliage |

`attended` is a state, not a class. An unattended `PROP` is legal only on `SHOULDER` / `OFF_ROAD`, or in a lane with an `unattended_permit` that adds a `NavigationObstacle` and a warning to traffic.

## Rules

- Every corridor declares `id`, `type` (`LANE`, `JUNCTION`, `SHOULDER`, `SIDEWALK`), `allowed_classes`, `speed_limit`, and `right_of_way`. Vehicles and agents may only enter corridors that allow their class.
- A `FIXTURE` inside a lane is invalid: either the lane is rerouted around it, or it receives an `unattended_permit` with a protected island. Do not pretend it is `DECOR` to make traffic flow.
- Junction gaps are either a declared `JUNCTION` polygon with continuous collider and navmesh, or a declared `CLOSED_GAP` with a physical barrier. An undeclared gap is a preflight failure.
- Spawning uses `RESERVE → TELEGRAPH → MATERIALIZE → ACTIVATE`. Query clearance and nav containment before reserving; enable the collider with `set_deferred()` after materialization. No instant appearance inside occupied space.
- Vehicles follow a lane centerline with lateral error. Beyond the threshold they enter `OFF_LANE`: slow down, steer back, or pull into a declared `SHOULDER` slot. Never teleport to the lane.
- At a junction, claim an ordered `junction_slot` by arrival time plus `right_of_way`. Followers keep distance bands from the navigation skill. Two vehicles must not claim one slot.
- Vehicle-to-vehicle contact uses the same contact resolver as other objects: impulse, mass ratio, and derived damage. If contact is unavoidable, brake — do not disable collision or clip through.
- An unattended `PROP` in a lane gets one of three resolutions: tow to `SHOULDER` via the push interaction, become a permitted obstruction with nav avoidance and warning, or block the corridor explicitly and repath traffic. Silence is not a valid outcome.
- Emit `occupancy_changed(entity_id, from, to)` on any placement or attendance change. Navigation, traffic, camera, and UI subscribe to that signal instead of polling scene nodes.

## Enforcement points

The invariant is only effective when it is enforced at three gates:

1. **Load-time preflight:** reject level data with `UNDECLARED_OCCUPANT`, `GAP_IN_CORRIDOR`, or `COLLIDER_GAP` before gameplay starts. A broken corridor must fail visibly in the editor/test output, not become a runtime patch.
2. **State-change gate:** every placement, attendance, slot claim, and spawn passes through a validator that checks class, corridor, footprint, nav representation, and permit. An invalid change is rejected atomically and emits `occupancy_rejected(entity_id, code)`; it does not leave half-updated colliders or nav data.
3. **Physics/activation gate:** lane keeping, junction claims, clearance queries, and contact resolution run in `_physics_process()`. Collider enables and disabled-state changes use `set_deferred()` / `call_deferred()`. No gate may repair space by writing `global_position` through an obstacle or into an occupied lane.

When all three gates are implemented and tested, the listed failure classes are rejected or surfaced instead of appearing as silent gameplay bugs. Without those gates, this skill is a design contract, not a proven runtime fix.

## Validation matrix

| Check | Failure code | Fix |
|---|---|---|
| In-lane entity has `corridor_id` and footprint | `UNDECLARED_OCCUPANT` | Register entry or move off lane |
| Navmesh reachable across every lane edge | `GAP_IN_CORRIDOR` | Add `JUNCTION` polygon or declare `CLOSED_GAP` |
| Collider continuous across junction | `COLLIDER_GAP` | Reconcile collider with nav geometry |
| Spawn slot clear and nav-contained | `SPAWN_BLOCKED` | Reserve another slot or wait for release |
| `attended == false` in lane without permit | `UNATTENDED_IN_LANE` | Tow, permit with obstacle, or close lane |
| Vehicle lateral error within threshold | `OFF_LANE` | Steer back or pull over; no teleport |
| One claim per junction slot | `SLOT_CONFLICT` | Order by arrival and right-of-way |

Run these as a preflight on the level data, and repeat the relevant checks when an entity changes state at runtime.

## Guides

- `references/occupancy-and-lane-contract.md`
- `references/junctions-gaps-and-spawns.md`
- `references/vehicle-collisions-and-recovery.md`

## Evidence discipline

- Read [evidence-and-assumption-control.md](references/evidence-and-assumption-control.md) before claiming that behavior exists, is implemented, is fixed, is faster, or is validated.
- Record material claims in [evidence-ledger-template.md](references/evidence-ledger-template.md) with claim, evidence, status, and next validation step.

## Validation checklist

- [ ] Every road-space entity has class, corridor, placement, and attendance state.
- [ ] No in-lane entity lacks a nav representation or a valid permit.
- [ ] Junction gaps are either connected or explicitly closed; no undeclared gap.
- [ ] Spawns reserve a clear, nav-contained slot and activate colliders deferred.
- [ ] Vehicles keep to lane centers or enter `OFF_LANE` recovery; no teleport.
- [ ] Junction slots are claimed once, ordered by right-of-way.
- [ ] Vehicle contacts use the shared impulse resolver; braking replaces clipping.
- [ ] Occupancy changes emit one signal; no per-frame scene polling.
- [ ] Minimal diff: only involved entries, corridors, and slots changed.
