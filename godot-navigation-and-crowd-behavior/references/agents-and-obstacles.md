# Agents and obstacles

Load when setting up navigation agents, radii, collision layers, and temporary blockers.

## Agent configuration

- One `NavigationAgent2D` / `NavigationAgent3D` per moving actor. Cache it in `@onready var`.
- `agent_radius` (or `path_desired_distance`) must match the actor's collider radius. A larger agent refuses valid gaps; a smaller one scrapes walls.
- Set `target_position` only when the target changes. Calling it every frame forces constant repaths and frame spikes.
- Read `get_next_path_position()` once per physics frame and steer with `velocity`; keep movement in `_physics_process()`.

```gdscript
func set_destination(point: Vector3) -> void:
	if point.is_equal_approx(_target):
		return
	_target = point
	agent.target_position = point
```

## Layers mirror the obstacle taxonomy

Reuse the interaction skill's classes instead of inventing new collision conventions:

| Class | Physics | Navigation | Actor response |
|---|---|---|---|
| `DECOR` | no collider or query-only | ignored | walk through |
| `PUSHABLE` | collider on obstacle layer | `NavigationObstacle` with low avoidance | contact can request push |
| `BLOCKING` | collider on obstacle layer | `NavigationObstacle` with normal avoidance | avoid, never push |
| `DYNAMIC` (other actors) | actor layer | neighbor avoidance | separation |

- Do not rebake the navmesh at runtime for one rock or a parked vehicle. Use `NavigationObstacle` with a radius that matches the collider.
- Remove or shrink the `NavigationObstacle` when a `PUSHABLE` object is actually pushed away; keep nav data in sync with physics.
- If an actor is seated, carried, or held, disable its agent (`agent.set_avoidance_enabled(false)` and skip steering) so it does not block others from a slot it no longer uses.
- Fluid volumes deeper than the wading threshold are non-walkable nav regions; swimming uses a separate navigation layer or direct steering. See the interaction skill's surface-response reference for depth, flow, and enter/exit hysteresis. Stuck recovery must not request a push through fluid.

## Bottlenecks

- In corridors and doorways, reduce separation weight rather than increasing it. Strong separation in a narrow space produces deadlock.
- Assign one lane per direction when a passage is narrower than two actors.
- Reserve station slots from the object taxonomy skill before pathing to them; two actors must never path to the same slot.

## Checklist

- [ ] Agent radius matches collider; target set on change only.
- [ ] Temporary blockers use `NavigationObstacle`, not runtime rebake.
- [ ] Layers mirror `DECOR` / `PUSHABLE` / `BLOCKING` / `DYNAMIC`.
- [ ] Agents disabled while seated, carried, or held.
- [ ] Narrow passages reduce separation or use one-way lanes.
