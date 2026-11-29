# Occupancy and lane contract

Load when defining what may occupy road space and how that decision is stored.

## Entry shape

```gdscript
class OccupancyEntry:
	var entity_id: StringName
	var occupancy_class: StringName   # FIXTURE, PROP, AGENT, SPAWN_SLOT, DECOR
	var corridor_id: StringName       # &"none" when off-road
	var placement: StringName         # IN_LANE, SHOULDER, OFF_ROAD
	var attended: bool
	var owner_id: int                 # 0 when unattended
	var unattended_permit: bool
	var footprint: Rect2              # or AABB / shape resource in 3D
```

Store entries as `Resource` / `RefCounted` data keyed by `entity_id`. Scenes render them; they do not own the placement decision.

## Corridor shape

```gdscript
class Corridor:
	var id: StringName
	var type: StringName              # LANE, JUNCTION, SHOULDER, SIDEWALK
	var allowed_classes: Array[StringName]
	var speed_limit: float
	var right_of_way: int
	var centerline: PackedVector2Array # or PackedVector3Array
```

A corridor is the authority for "where vehicles may go". `centerline` is also what lane-keeping steers toward, so navigation and traffic read the same geometry.

## Placement rules

- `placement == IN_LANE` requires a non-`none` `corridor_id`, a registered footprint, a nav representation, and either `attended == true` or `unattended_permit == true`.
- `FIXTURE` with `IN_LANE` and no permit is invalid. Reroute the lane around it, or issue a permit with a protected island and `NavigationObstacle`.
- `PROP` with `attended == false` is legal only on `SHOULDER` or `OFF_ROAD`, unless permitted as a lane obstruction.
- `SPAWN_SLOT` is reserved space, not an occupant. It becomes an occupant only after `ACTIVATE` in the spawn sequence.
- `DECOR` has no footprint and no nav representation. If it can block movement, it is not decor.

## Changing state

- Route every change through `occupancy_changed(entity_id, from, to)`.
- On `IN_LANE → SHOULDER`, add or update the `NavigationObstacle` and release the lane claim in the same transaction.
- On `attended → unattended`, check the permit before allowing the entity to remain in lane; otherwise schedule a tow via the push interaction.
- Never change collision layers directly to hide an invalid placement. Fix the entry.

## Checklist

- [ ] Entries are data with stable ids; no scene path stored in placement data.
- [ ] In-lane entities satisfy corridor, footprint, nav, and attendance rules.
- [ ] Fixtures in lanes are rerouted around or explicitly permitted.
- [ ] Unattended props are off lane or permitted obstructions.
- [ ] State changes emit one signal and update nav data together.
