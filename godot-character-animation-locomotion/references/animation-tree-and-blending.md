# AnimationTree and blending

Load when building or debugging the blend graph, parameters, and transition timing.

## Graph layout

- Root state machine with locomotion states: `IDLE`, `WALK`, `RUN`, `TURN`.
- Upper-body blend layer for interactions: `REACH`, `CARRY`, `PHONE`, `MOUNT`, `SIT`.
- Face/accessory layer is last, so it is not overwritten by body blends.
- Use blend masks by bone/slot so upper-body overlays do not move legs or root.

## Parameters

Keep a small parameter set, driven once per frame from state:

| Parameter | Source |
|---|---|
| `speed` | horizontal velocity magnitude |
| `move` | normalized speed for locomotion blend |
| `turn` | angular velocity, signed |
| `interaction` | int/enum from interaction FSM |
| `carry` | bool or weight from carry state |

```gdscript
func _update_animation(delta: float, speed: float) -> void:
	var target := clampf(speed / run_speed, 0.0, 1.0)
	tree.set("parameters/move/blend_amount", lerp(
		tree.get("parameters/move/blend_amount"), target, 1.0 - exp(-12.0 * delta)
	))
	tree.set("parameters/turn/blend_amount", clampf(absf(turn_rate) / max_turn, 0.0, 1.0))
```

## Transition rules

- Use blend times 0.1–0.2 s for locomotion, 0.15–0.3 s for interaction states.
- Avoid instant switches except at authored impact frames.
- Cancel and release use the reverse transition, not a jump back to `IDLE`.
- If a precondition fails, hold the previous valid state until the interaction resolves.

## Synchronization with interactions

- Export named signals or method-track calls at the contact frame: `reach_peak`, `seat_contact`, `handoff`.
- The interaction skill's `ATTACH` happens on those signals, not on a timer in `_process()`.
- Ensure the animation state re-enters locomotion only after release has restored collision and AI.

## Checklist

- [ ] Graph has locomotion, upper-body, and accessory layers with masks.
- [ ] Parameters are few, named, and updated once per frame.
- [ ] Blend times are explicit; cancels reverse rather than snap.
- [ ] Contact frames emit named signals consumed by interaction state.
