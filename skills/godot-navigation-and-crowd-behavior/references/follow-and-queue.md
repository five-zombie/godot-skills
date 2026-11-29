# Follow and queue

Load when NPCs follow a leader, queue at a door or dispenser, or recover from being stuck.

## Follow distance bands

- Follow a **slot**, not the leader's exact position. Define `follow_point` on the leader's rig or station.
- Use hysteresis: start moving when distance exceeds `enter_distance`, stop at `exit_distance` (for example 3.0 / 2.2 m). Without a band the follower oscillates.
- Scale the band by leader speed: larger at a run, tighter at a walk.
- Stop at the follow point; never steer into the leader's collider. The leader's collision layer stays active.
- For vehicles, use the seat or tow slot from the interaction skill's transportation reference, and disable follower steering while `SEATED`.

## Queue protocol

1. A station owns ordered slots: `queue_0`, `queue_1`, ... and a `service` slot.
2. An actor claims the **next free slot atomically** before pathing. Claim and slot release are transactions, like inventory commands.
3. Actors move only to their claimed slot. When the front slot is released on a signal, everyone advances one slot — no one recomputes independently.
4. A leaving actor releases its slot on `slot_released`; a cancelled actor returns its slot before entering any other state.
5. Do not let a queue member path to the service slot while it is occupied.

## Stuck detection and recovery

- Track displacement over a short window (for example 0.5 s). Low displacement with a remaining target means stuck.
- Escalate in order:
  1. Sidestep probe: try a small offset to the left or right, whichever is clear.
  2. Request repath once; rate-limit repaths so a jam cannot spam them.
  3. If the blocker is `PUSHABLE`, request the push interaction from the interaction skill.
  4. Wait and retry with a cooldown.
  5. If all fail, enter `BLOCKED` and report the reason. Do not loop forever.
- **Never fix stuck by setting `global_position` past the obstacle.** That breaks the no-teleport contract and desynchronizes animation and physics.
- Emit `navigation_failed(reason)` so dialogue, quest, or AI systems can react instead of leaving the actor frozen.

## Checklist

- [ ] Follow uses a slot with enter/exit distance hysteresis.
- [ ] Follower stops before the leader's collider; seated actors stop steering.
- [ ] Slots claimed atomically and released on signal.
- [ ] Stuck recovery escalates: sidestep → repath → push → wait → `BLOCKED`.
- [ ] No teleport; failure reported with a reason.
