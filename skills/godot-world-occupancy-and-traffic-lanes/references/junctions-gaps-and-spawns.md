# Junctions, gaps, and spawns

Load when a junction has a hole in navmesh or collider, or when an object appears inside traffic.

## Junction contract

- Every junction is a `JUNCTION` corridor with a polygon that connects all incoming lane edges. Its collider must cover the same walkable area.
- A junction without a polygon is not a shortcut: it is either added as a `JUNCTION` or declared `CLOSED_GAP` with a physical barrier and no nav link.
- Junction slots are named (`junction_0`, `junction_1`) and claimed atomically. Order is arrival time plus `right_of_way`.
- A vehicle claims before entering. If the slot is taken, it waits on its lane; it does not enter and brake inside the junction.

## Gap preflight

Run on level load and after any nav or collider edit:

1. Flood-fill nav polygons from each spawn point.
2. For every lane edge, assert the next corridor is reachable. Unreachable edges produce `GAP_IN_CORRIDOR`.
3. Raycast or shape-cast across each junction boundary to confirm collider continuity. A hole produces `COLLIDER_GAP`.
4. Assert nav and collider agree: a nav-walkable cell with no floor collider, or a collider with no nav polygon, is a mismatch.
5. Report `{corridor_id, edge_id, code}` once. Do not silently patch at runtime by teleporting an agent across the hole.

## Spawn sequence

`RESERVE → TELEGRAPH → MATERIALIZE → ACTIVATE`

1. **Reserve:** pick a `SPAWN_SLOT` whose clearance query is empty and whose point is inside a nav polygon.
2. **Telegraph:** show a warning or light for a short beat so nearby traffic can yield.
3. **Materialize:** create or show the visual at the reserved slot. It has no active collider yet.
4. **Activate:** enable collision with `set_deferred()` and register the `OccupancyEntry`.

A failed clearance or nav check returns `SPAWN_BLOCKED`; choose another slot or wait. Never spawn directly into a lane cell that is already occupied.

## Despawn and relocation

- Release the slot on `occupancy_changed`, then disable the collider deferred.
- Relocation uses the same reserve sequence at the destination; it is not an absolute `global_position` write while traffic is nearby.
- If a vehicle must be removed after a crash, clear its junction claim first so the slot can be reused.

## Checklist

- [ ] Every junction has a nav polygon and matching collider, or is a declared closed gap.
- [ ] Junction slots claimed atomically with right-of-way order.
- [ ] Preflight reports gap codes with corridor and edge ids.
- [ ] Spawns reserve a clear, nav-contained slot and activate deferred.
- [ ] No runtime teleport is used to cross a gap or enter traffic.
