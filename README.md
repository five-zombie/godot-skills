# Godot Character Systems Skill Bundle

A library of eleven English-language skills for Godot 4.4+ character systems and shared-world rules. Each skill lives in `skills/<skill-name>/` with a `SKILL.md`, optional `references/`, and an `agents/openai.yaml` interface. Installable `.skill` packages are kept in `packages/`. The repository also works as an Antigravity plugin via `plugin.json`.

These skills describe **rules and contracts**, not tutorials. They are meant to be loaded when an AI agent designs or debugs a feature, so the result stays consistent across character, interaction, inventory, navigation, road-space occupancy, traffic, camera, story, and networking work.

## Shared conventions

- **Data over nodes:** profiles, items, quests, and slots are `Resource` / `RefCounted` data; scenes only render them.
- **Explicit states:** `none` is a value, not a missing node. Empty slots use `&"none"`.
- **No teleport fixes:** blocked movement is resolved with collision classes, step-up, push interactions, navigation sidestep, and repath — never by setting `global_position` past an obstacle.
- **Transactions:** every mutation validates all preconditions first, then applies, then emits one signal. A cancel leaves no partial state.
- **Single transform source:** animation drives the transform or code drives it, never both in the same frame.
- **Derived responses:** surface, object, and contact behavior comes from paired material profiles and impulse, never from `if name == "rock"`.
- **Declared occupancy:** road-space entities have an occupancy class, corridor, placement, and attendance state; an undeclared in-lane entry is rejected instead of patched with a teleport.
- **Performance:** cached `@onready` refs, no `get_node()` in hot loops, delta-based smoothing, disabled processing while seated/carried, and GDExtension only for profiler-proven bottlenecks.

## Skills by layer

### 1. Foundation — performance and migration

| Skill | Use it for | Potential |
|---|---|---|
| `gdscript-performance-memory-cpu` | Allocation, caching, physics-loop discipline, deferred calls | Keeps dense scenes stable: many actors, particles, and contact events without GC spikes or frame hitches |
| `gdext-rust-performance-migration` | Moving measured bottlenecks into Rust | Escapes a profiler-proven hot path without rewriting the whole game in C# or Rust |

### 2. Character and presentation

| Skill | Use it for | Potential |
|---|---|---|
| `godot-modular-character-customization` | Named rig slots, part profiles, 2D pixel-art and 3D voxel/poly variants | Swappable outfits, body parts, and accessories that still satisfy attachment contracts |
| `godot-character-animation-locomotion` | AnimationTree layers, root motion, IK, contact frames, `WADE` / `SWIM` / `SLIP` / `RIDING` states | Movement that reads as weighty and intentional; interactions synchronized to contact frames instead of timers |
| `godot-camera-framing-and-feedback` | Focus modes, camera collision, impulse-driven shake | Readable framing during hand-offs, vehicle seats, rough ground, and crowded spaces |

### 3. Interaction core

| Skill | Use it for | Potential |
|---|---|---|
| `godot-character-interaction-transitions` | Affordance taxonomy, phased transitions, obstacles and traversal, doors/shutters/lifts, handcarry, transport, exchange, object and surface contact response | One consistent rule set for every "actor touches thing" moment — from picking up a mug to riding a lift through a shutter |

### 4. State and progression

| Skill | Use it for | Potential |
|---|---|---|
| `godot-inventory-and-recipe-state` | Stacks, containers, atomic recipes, exchange, `wet` / `hygiene` state, versioned persistence | Cooking, crafting, trading, and save/load where a cancel never leaves half-applied state |
| `godot-dialogue-and-quest-state` | Dialogue graphs, condition-gated choices, event-driven objectives, atomic rewards | Story that reacts to what the player actually did, without dialogue and quests mutating each other directly |

### 5. World occupancy and traffic

| Skill | Use it for | Potential |
|---|---|---|
| `godot-world-occupancy-and-traffic-lanes` | Occupancy classes, lane corridors, junction gaps, unattended props, spawn clearance, right-of-way, vehicle collisions | Roads where fixtures, carts, motorcycles, cars, and pedestrians share one declared contract instead of per-object exceptions |

### 6. Movement and world

| Skill | Use it for | Potential |
|---|---|---|
| `godot-navigation-and-crowd-behavior` | Agents, avoidance, follow bands, queues, dynamic links, no-teleport stuck recovery | NPCs that walk, follow, and queue without overlapping, jamming, or clipping through non-walkable fluid |

### 7. Networking

| Skill | Use it for | Potential |
|---|---|---|
| `godot-multiplayer-interaction-authority` | Authority, validated RPCs, slot claims, prediction, reconciliation | Online hand-offs and shared containers that agree across peers without duplicate items |

## Game genre fit

| Genre | Core set | Add when |
|---|---|---|
| **Slice of life / cozy sim** | interaction, animation, inventory, camera | dialogue/quest for neighbor stories; navigation for townsfolk; surface response for rain and mud; world occupancy for town traffic |
| **Cooking / restaurant sim** | interaction, inventory/recipe, animation, camera | dialogue for orders and regulars; multiplayer for co-op kitchens |
| **Farming / life sim** | interaction, inventory, surface response, navigation | modular customization for seasonal outfits; quests for seasonal events; carriers for tractors and lifts; world occupancy for farm roads |
| **Adventure / narrative RPG** | interaction, dialogue/quest, inventory, camera | navigation for companions; obstacles/traversal for doors and shutters; multiplayer for co-op |
| **Survival / exploration** | surface response, obstacles/traversal, animation, camera | inventory/recipe for crafting; navigation for wildlife; performance for large maps |
| **City / crowd / transport sim** | navigation, world occupancy, interaction, camera, obstacles/traversal | animation for riders; multiplayer for shared vehicles; performance for crowd density |
| **Stealth / action** | obstacles/traversal, animation, camera, navigation | interaction for doors and carried bodies; dialogue for suspect interrogations |
| **Co-op / online** | multiplayer authority, inventory, interaction, navigation | camera and animation for readable local/remote distinction; performance for replication load |
| **Mobile / low-end targets** | performance foundation, interaction, animation, camera | GDExtension migration only after profiling; reduce crowd and contact frequency |

## Example scenario slices

### Slice of life — a rainy morning at home

1. Actor wakes, walks to the kitchen, and decelerates into `APPROACH`.
2. Hand IK reaches for a mug on a named `hand_r` slot; the contact frame, not a timer, commits the pickup.
3. The mug is filled at the dispenser slot via an atomic inventory transaction; `contents` lives on item data.
4. Sipping keeps a water-only held mug usable; setting it down applies the `wet` / `hygiene` rule through the same transaction.
5. Rain creates puddles: low `friction` plus small `depth` gives a brief slip and splash, with `DRY → WADING` hysteresis at the doorway.
6. Actor sits at the table; camera enters `FOCUS` on the actor + mug + chair pair and returns via reverse blend on release.
7. A neighbor knocks; a dialogue `condition` reads the quest flag and offers a choice gated by `requires`.

Skills: interaction, inventory, animation, surface response, camera, dialogue/quest.

### Cooking — pot on stove, then a dirty plate

1. Pot occupies `pot_0`; ingredients occupy `table_0`. Both are preconditions, not timed events.
2. Recipe order is enforced by `requires`: pot placed → ingredients added → station active.
3. Consume inputs and produce the cooked output in one transaction; a failed station check leaves all items untouched.
4. Eating transfers the plate to `hand_r`; release runs the hygiene rule as part of the same transaction.
5. A metal pan hitting a metal stove produces a clang with no splash — derived from the material pair, not from object names.

Skills: inventory/recipe, interaction, surface response, animation, camera.

### Rainy street — puddle, river, and a rolling shutter

1. A shallow puddle causes brief traction loss and one splash, with a per-source cooldown.
2. The river is a `FLUID` volume with `flow` and large `depth`: the actor transitions `WADING → SWIMMING`, drag and current apply in `_physics_process()`, and the region is non-walkable in navigation.
3. An NPC cannot push through the river; stuck recovery escalates to sidestep and repath, never teleport.
4. At the shop, the rolling shutter's collider and navigation obstacle follow `CLOSED → OPENING → OPEN`; passage requires measured clearance, not animation progress.
5. Contact from the wet ground feeds impulse-driven camera shake on a child offset node.

Skills: surface response, navigation, obstacles/traversal, camera, animation.

### Apartment block — doors and a lift

1. A hinged door holds `OPEN` while an actor is in its sweep area; a locked door emits `locked(reason)` from a `requires` check.
2. Only one actor claims the operating slot; others wait on queue slots and advance on `slot_released`.
3. The lift carries occupants by per-frame transform delta into `RIDING`; locomotion and navigation are suppressed, camera follows the carrier slot.
4. Doors obey `ARRIVE → OPEN → DWELL → CLOSE → DEPART`; an occlusion check blocks closing.
5. If the lift is unavailable, agents repath via the stairs instead of walking into the shaft.

Skills: obstacles/traversal, navigation, interaction, camera, animation.

### Town square — NPC crowd at a dispenser

1. The dispenser owns ordered slots; actors claim them atomically before pathing.
2. Separation weight is reduced in the narrow queue lane to avoid deadlock.
3. On `slot_released`, everyone advances one slot — no independent repathing per actor.
4. A dialogue event marks the objective complete; the quest system consumes the same event, and dialogue never writes quest state directly.
5. With many actors, disable agents while seated/carried and cache all slot references; profile before considering GDExtension.

Skills: navigation, interaction, dialogue/quest, performance.

### Market street — blocked lane, junction gap, and sudden spawn

1. A utility pole in the road is a `FIXTURE` entry with a `corridor_id`. Preflight rejects it unless the lane is rerouted around a protected island or the fixture receives an unattended permit.
2. An unattended cart is a `PROP`. It is legal only on the shoulder or off-road; in a lane it must be towed, permitted with a nav obstacle and warning, or used to close the corridor explicitly.
3. The four-way junction has a `JUNCTION` polygon and a matching collider. A missing polygon is `GAP_IN_CORRIDOR`; a collider hole is `COLLIDER_GAP`. Neither is patched by teleporting an agent across the hole.
4. A motorbike appears through `RESERVE → TELEGRAPH → MATERIALIZE → ACTIVATE`: the spawn slot must be clear and nav-contained, and the collider activates deferred after the visual exists.
5. A car leaving its centerline enters `OFF_LANE`: it brakes, steers back, or pulls into a declared shoulder slot. It is never snapped back to the lane.
6. Vehicles claim junction slots by arrival plus right-of-way; contact between two vehicles uses the shared impulse resolver with mass ratio and cooldown, and emergency braking replaces clipping.

Skills: world occupancy and traffic lanes, navigation, interaction, camera, performance.

### Co-op hand-off

1. Client predicts only its own actor and reach animation; it does not remove an item locally.
2. Server validates proximity, preconditions, and slot availability, then commits ownership on the contact-frame event.
3. A competing claim receives `reject(SLOT_TAKEN)` and keeps its item.
4. Prediction is reconciled by `state_hash` with smoothed local correction; other peers are never teleported by a client.

Skills: multiplayer authority, inventory, interaction, animation.

## Starter sets

- **Small cozy scene:** interaction + animation + inventory + camera.
- **Add story:** + dialogue/quest.
- **Add townsfolk:** + navigation + surface response.
- **Add town traffic:** + world occupancy and traffic lanes for fixtures, lanes, junctions, spawns, and vehicles.
- **Add architecture:** obstacles/traversal is already inside the interaction skill.
- **Add online play:** + multiplayer authority.
- **Add scale:** performance foundation first, GDExtension only after profiling.

## Repository layout

```text
.
├── README.md
├── bundle.json
├── package.json
├── plugin.json
├── LICENSE
├── .github/workflows/validate-skill.yml
├── scripts/validate-skill-package.py
├── scripts/validate-evidence.py
├── tests/test_plugin_manifest.py
├── packages/
│   └── <skill-name>.skill
└── skills/
    └── <skill-name>/
        ├── SKILL.md
        ├── agents/openai.yaml
        └── references/
            ├── evidence-and-assumption-control.md
            ├── evidence-ledger-template.md
            └── ...
```

`skills/` contains skill directories only. Every `SKILL.md` declares `name`, `description`, and `metadata.short-description`; the matching `agents/openai.yaml` repeats that short description and enables implicit invocation. Every skill also ships the evidence-control reference and an evidence ledger template, so claims about behavior, performance, and validation must be backed by a scoped status instead of inference.

## Install

### With the skills CLI

```bash
npx skills add five-zombie/godot-skills --skill godot-character-interaction-transitions
```

To install all eleven:

```bash
for skill in \
  gdscript-performance-memory-cpu \
  gdext-rust-performance-migration \
  godot-modular-character-customization \
  godot-character-interaction-transitions \
  godot-character-animation-locomotion \
  godot-inventory-and-recipe-state \
  godot-navigation-and-crowd-behavior \
  godot-world-occupancy-and-traffic-lanes \
  godot-camera-framing-and-feedback \
  godot-dialogue-and-quest-state \
  godot-multiplayer-interaction-authority
do
  npx skills add five-zombie/godot-skills --skill "$skill"
done
```

### As an Antigravity plugin

```bash
agy plugin install https://github.com/five-zombie/godot-skills.git
```

The plugin installs as `godot-skills` and exposes commands such as `/godot-skills:godot-character-interaction-transitions`.

### Manually

Copy a `skills/<skill-name>/` directory into your skills directory, or copy a `.skill` package from `packages/`. `bundle.json` lists all eleven skills with their source paths, package paths, and categories.

## Validation and packaging

Validate a source folder:

```sh
python3 path/to/skill-creator/scripts/quick_validate.py <skill-dir>
```

Validate a skill package in this repository:

```sh
python3 -B scripts/validate-skill-package.py skills/<skill-name>/
```

Validate an evidence ledger:

```sh
python3 -B scripts/validate-evidence.py skills/<skill-name>/references/evidence-ledger-template.md
```

Repackage a skill:

```sh
python3 -m scripts.package_skill <skill-dir> .
```

All skills in this bundle pass validation, and all bundled evidence ledger templates pass the evidence validator.
