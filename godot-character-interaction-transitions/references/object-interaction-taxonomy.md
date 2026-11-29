# Object interaction taxonomy

Load this file when deciding how an AI should reason about props, tools, stations, and consumables. Do not hardcode one script per prop; classify it and compose actions.

## Affordance classes

| Class | Examples | Allowed primitives |
|---|---|---|
| `PICKUP` | phone, glass, pot, plate | grasp, move, inspect, use_at, release |
| `SOURCE` | dispenser, tap, stove, sink | provide, activate, receive |
| `TOOL` | broom, sponge, cloth | grasp, apply_to, return |
| `STATION` | table, counter, sink top | place, receive, anchor |
| `CONSUMABLE` | water, ingredients, soap | consume, fill, apply |
| `BARRIER` | rock, stair, low wall | traverse, push, climb (see obstacles reference) |

## State vector

Every interactive prop carries a small explicit state:

- `location`: `world` | `held` | `slot` | `station`
- `contents`: `empty` | `water` | `mix` | `meal` | ...
- `hygiene`: `clean` | `in_use` | `dirty` | `washing`
- `active`: `on` | `off` (stove, dispenser)
- `holder`: actor id or `&"none"`

Usability is derived from these fields plus action preconditions, not from the prop's class name.

## Action grammar with preconditions and effects

Define actions as data, then let the AI chain them:

| Action | Requires | Effects |
|---|---|---|
| `grasp(prop)` | `location == world`, hand empty | `location = held`, `holder = actor` |
| `move_to(prop, slot/station)` | `location == held` | `location = slot` |
| `fill(prop, source)` | held, source active, source has resource | `contents = resource` |
| `use_at(prop, target)` | held, target accepts prop | target effect |
| `release(prop, station)` | held | `location = station`, hygiene rule |
| `wash(prop)` | at sink, `hygiene == dirty` | `hygiene = clean`, `contents = empty` |
| `activate(station)` | all preconditions met | `active = on` |

If a precondition is missing, request the missing action instead of skipping ahead. Order comes from preconditions: a pot must be on the stove before ingredients are added, and the stove turns on after both.

## Sequencing rules

- Tasks follow `ACQUIRE → MOVE → APPLY → RELEASE`, repeated per sub-goal.
- A prop can be used while held if its state still permits it. Example: a glass with water only stays usable until it is released.
- Multi-step tasks are compositions, not special cases: cooking, drinking, sweeping, and phone use all reduce to the same grammar with different props/stations.
- Cancelling a task restores the last valid state combination rather than leaving a half-used prop.

## Hygiene lifecycle

- `clean → in_use → dirty → washing → clean`.
- The transition to `dirty` is an explicit event, not elapsed time or distance:
  - A water-only container becomes dirty on `release`, not on sip; it remains usable while held.
  - Other drinks or meals can become dirty on sip/bite according to the rule.
  - Plates become dirty on release after a meal, not while the actor is still eating.
- `wash` completes through a signal; a partial wash remains in `washing`.
- Never infer dirtiness from proximity; use release/contact signals.

## Tool and station rules

- Tools return to a home slot after use unless the task explicitly keeps them in hand.
- Stations own placement slots; props parent to those slots, never to the floor.
- "Empty slot" and "tool returned" are explicit states, not missing nodes.

## Checklist

- [ ] Props use a shared state vector; no bespoke script for the same pattern.
- [ ] Actions declare `requires` and `effects`; the AI chains by preconditions.
- [ ] Hygiene transitions are event-driven with the water-only held exception.
- [ ] Tools and stations use slots with explicit empty states.
- [ ] Cancel returns state to the previous valid combination.
