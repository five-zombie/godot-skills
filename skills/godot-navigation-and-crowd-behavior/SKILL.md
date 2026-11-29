---
name: godot-navigation-and-crowd-behavior
description: Rules for NPC navigation, avoidance, following, queueing, and stuck recovery in Godot 4.4+ — NavigationAgent setup, collision layers versus temporary obstacles, separation between actors, follow distance, door or dispenser queues, and path failure fallback without teleporting. Use this skill when NPCs overlap, jam at bottlenecks, fail to reach a target, follow a vehicle poorly, or when repathing causes frame spikes.
metadata:
  short-description: "Move NPC crowds without overlap, jams, or teleport fixes"
---

# Godot Navigation & Crowd Behavior

## Purpose and scope discipline

- Make multiple movers reach their targets without overlapping, jamming, or being teleported out of trouble.
- Target version: Godot 4.4+.
- Use for NPC movement, following, queueing, and path recovery.
- Core principle: **navigation agrees with collision classes.** If the navmesh and the physics layers disagree, actors will push into walls or freeze.
- Minimal diff: adjust the agents and layers involved; do not rebuild the whole navmesh for one actor.
- Related skills: `godot-character-interaction-transitions` for `APPROACH` and obstacle classes, `godot-character-animation-locomotion` for locomotion states, `godot-world-occupancy-and-traffic-lanes` for lane corridors, junction gaps, unattended props, and vehicle traffic, `gdscript-performance-memory-cpu` for cached refs and hot-loop discipline.

## Shared rules

### Agents and targets

- One navigation agent per moving actor. Set the target on state change, not every frame.
- Use `NavigationAgent3D` / `NavigationAgent2D` with a radius that matches the actor collider.
- Temporary blockers use `NavigationObstacle` with the obstacle class from the interaction skill. Do not rebake the navmesh at runtime for a single rock.
- Collision layers/masks must mirror the obstacle taxonomy: `DECOR` does not block, `PUSHABLE` responds to contact, `BLOCKING` is avoided.

### Avoidance and separation

- Enable neighbor avoidance/separation with a radius based on actor size. Too small causes overlap; too large causes deadlock in corridors.
- Never let two agents claim the same destination slot. Slots are explicit and claimed atomically.
- Scale separation weight down in narrow spaces rather than pushing harder.

### Follow and queue

- Follow uses a target slot plus a distance band with hysteresis, not an exact position.
- A follower stops at the leader's follow point; it does not walk into the leader's collider.
- Queues use ordered slot claims: first in line owns the next slot; others wait. A leaving actor releases its slot on a signal.
- Door and dispenser queues use the same station slots from the object taxonomy skill.

### Stuck detection and recovery

- Track displacement over a short window. Low movement while a target remains → stuck.
- Recovery order: sidestep probe → request repath → request push interaction for `PUSHABLE` obstacles → wait and retry.
- Never fix stuck by setting `global_position` past the obstacle. That breaks the no-teleport contract.
- If no recovery works, enter a `BLOCKED` state and report the reason instead of looping forever.

### Performance

- Cache paths and repath only on target change, obstacle change, or a slow timer.
- Disable navigation processing while `SEATED`, `CARRY`, or `HELD`.
- Avoid `get_node()` in loops; cache agent and slot references in `@onready var`.

## Evidence discipline

- Read [evidence-and-assumption-control.md](references/evidence-and-assumption-control.md) before claiming that behavior exists, is implemented, is fixed, is faster, or is validated.
- Record material claims in [evidence-ledger-template.md](references/evidence-ledger-template.md) with claim, evidence, status, and next validation step.

## Validation checklist

- [ ] Agent radius matches collider; target set on state change only.
- [ ] Temporary obstacles use `NavigationObstacle`, not runtime rebake.
- [ ] Layers/masks follow the obstacle taxonomy.
- [ ] Separation radius tuned; no two agents claim one slot.
- [ ] Follow uses distance bands with hysteresis; queues release slots on signal.
- [ ] Stuck recovery escalates without teleporting.
- [ ] Navigation disabled while seated/carried; paths cached.
- [ ] Minimal diff: only involved agents and slots changed.

## Guides

- `references/agents-and-obstacles.md`
- `references/follow-and-queue.md`
