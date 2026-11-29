---
name: gdscript-performance-memory-cpu
description: Strict rules for CPU performance, memory efficiency, Big O complexity, runtime and concurrency safety, pragmatic SRP/KISS/YAGNI, and when to escalate to GDExtension (Rust) in Godot 4.4+ game development. Use this skill whenever you write, review, or optimize GDScript, investigate frame pacing or profiler bottlenecks, audit hot paths, or decide whether a system should move to Rust.
metadata:
  short-description: "Optimize GDScript CPU and memory with profiler-backed discipline"
---

# GDScript Performance, Memory & CPU (Godot 4.4+)

## Purpose and scope discipline

- Keep the 16.6 ms frame budget (60 FPS) by monitoring CPU frame time, GPU frame time, physics time, and GDScript execution **separately**, since CPU and GPU work can overlap.
- Minimize runtime allocations, prevent runtime errors, race conditions, and over-engineering, and exhaust Godot's built-in C++ features before escalating to GDExtension (Rust).
- Core principle: **optimize only what is proven to be a bottleneck.** Never sacrifice maintainability for theoretical performance.
- Target version: Godot 4.4+ (typed dictionaries and GDScript 4.4 VM optimizations).
- Scope discipline (minimal diff): apply these rules strictly to new code and to functions you are already changing. Do not refactor old files or functions outside the requested task, and do not optimize anything that has not been shown to be a problem.
- Two tiers:
  - **Tier 1 (always-on):** mandatory in every GDScript file.
  - **Tier 2 (hot path & scale):** only for heavy systems, large entity counts, or bottlenecks measured in the Profiler.
- Companion skill (Rust): when writing, auditing, or migrating code to GDExtension Rust (`gdext`), load and follow the companion skill `gdext-rust-performance-migration`. The GDScript-side handoff is described in "Escalation trigger & facade" below.

Apply the rules in order: confirm the minimal-diff scope, apply Tier 1, measure, then apply Tier 2 only where the profiler justifies it.

## Tier 1: Always-on rules (all scripts)

### 1. Static typing, boundary safety & VM hygiene

- **Pragmatic static typing:** use explicit types on public APIs, class properties, parameters, return values, `Array[T]`, `Dictionary[K, V]`, and data boundaries. This enables VM opcode optimizations and reduces Variant boxing (some `Dictionary` methods still return Variant, so stay aware of them). Local variables may use type inference (`:=`) when the right-hand side is statically clear (not Variant).

  ```gdscript
  # BAD
  var speed = 10.0
  var targets = []
  func calc(a, b): return a + b

  # GOOD
  var speed: float = 10.0
  var targets: Array[Node3D] = []
  var lookup: Dictionary[int, Node3D] = {}

  func calc(a: float, b: float) -> float:
      var result := a + b  # Type inference is fine when the local type is clear
      return result
  ```

- **JSON / untyped data boundary:** `JSON.parse_string()` and external APIs return Variant (untyped `Array`/`Dictionary`). Never assign the result directly to `Array[T]` or `Dictionary[K, V]`; that causes a runtime error. Validate and convert explicitly at the boundary with `.assign()` or a loop.
- **Cache node references and avoid dangling references:** store frequently accessed child nodes in `@onready var`. Never call `get_node()` or `$Path/To/Node` inside loops, `_process()`, or `_physics_process()`. For dynamic node references whose lifetime is not bound to the parent (for example, other NPC or vehicle targets), check `is_instance_valid(ref)` before use, or clear them automatically via the `tree_exiting` signal.
- **No hidden allocations in per-frame loops:** do not call `get_tree().get_nodes_in_group(...)` in `_process()` / `_physics_process()` because it allocates a new `Array` each call. Do not leave `print()` or `print_debug()` in a hot path: console I/O is expensive and corrupts profiling accuracy.
- **Targeted StringName use:** the Godot 4 parser already converts string literals in built-in APIs (for example, `Input.is_action_pressed("accelerate")`). Use `&"..."` only for constants or variables that are stored and compared repeatedly (`const ACTION_GAS: StringName = &"accelerate"`) or as Dictionary keys.

### 2. Event-driven logic, physics safety & UI hygiene

- **Anti-polling:** do not put condition checks in `_process()` / `_physics_process()` when a signal, a Timer, or a state transition can handle them.
- **Physics belongs in `_physics_process()`:** all physics movement (`move_and_slide()`, `apply_force()`) and `PhysicsDirectSpaceState2D` / `PhysicsDirectSpaceState3D` access must run in `_physics_process(delta)`, not `_process(delta)`. `_process()` follows a fluctuating frame rate (causing jitter and desync with the default fixed 60 Hz physics step), and the physics space may be locked outside physics callbacks.
- **Safe mutation inside physics callbacks:** inside `body_entered`, `area_entered`, or other physics callbacks (while the physics query flush is in progress):
  - `add_child()` and other SceneTree structure mutations: use `call_deferred()`.
  - Collision state changes (for example, `collision_shape.disabled = true`): use `set_deferred()`.
  - `queue_free()`: may be called directly; it is internally scheduled for end of frame.
- **Event-driven UI (dirty flag):** never update UI text or properties every frame (`label.text = str(money)` triggers re-layout and font re-rendering). Update through signals or only when the value changes.
- **Disable processing when idle:** explicitly call `set_process(false)` and `set_physics_process(false)` when an entity no longer needs per-frame callbacks. Do not rely only on `if is_idle: return` at the top of `_process()`, because the C++ to GDScript call overhead still occurs every frame.

### 3. Memory lifecycle & anti-node bloat

- **Do not make everything a Node:** Nodes carry memory and SceneTree overhead. For pure data (inventory items, character stats, waypoints, quest data), use `Resource` or `RefCounted`.
- **Prevent leaks and Autoload retention:**
  - Watch for circular references between `RefCounted` objects; use `WeakRef` when needed.
  - Autoloads live for the entire game session. Clear Node references, temporary arrays, and large caches when the owning scene lifecycle ends and they are no longer needed.
- **Signal lambdas:** avoid connecting `func(): ...` lambdas to signals owned by emitters that outlive the listener (such as an Autoload or SignalBus) unless there is a disconnect mechanism. Prefer named methods or `CONNECT_ONE_SHOT`.
- **Orphan nodes:** watch the Monitors tab. Aim for no unintentional orphan nodes and no nodes without a clear lifecycle.

### 4. Pragmatic SRP, KISS & YAGNI

Apply design principles pragmatically, for a simple SceneTree and easy maintenance, without excessive OOP dogma.

- **KISS (flat and direct):** prefer simple implementations with no unnecessary abstraction layers. Do not assume inheritance or abstraction automatically causes performance bottlenecks; evaluate call cost, allocations, and dynamic dispatch in the Profiler. For 3–6 simple states, use `enum` + `match` in one script instead of a State Machine built from many child Nodes.
- **YAGNI (no premature abstraction):** do not create Managers, Factories, Service Locators, generic EventBuses, or object pools before a real need exists.
- **Godot-style SRP:** split large domains (movement/physics, UI, save/load) into separate files to avoid "God scripts" and make profiling easier. Do not split one entity into a dozen tiny child Nodes (`HealthNode`, `StaminaNode`, and so on); use private functions, inner classes, `RefCounted`, or `Resource`.

## Tier 2: Hot-path & scale rules

### 5. Big O, data structures & cheap math

- **Lookup and element removal:** replace `Array.has(x)` / `Array.find(x)` (O(n)) with a `Dictionary` (O(1)) for repeated lookups over large collections. Avoid `pop_front()`, `remove_at(0)`, and `erase()` (O(n)) in hot loops; use `pop_back()` (O(1)) or swap-and-pop when order does not matter.
- **Math and dispatch:** use `distance_squared_to()` instead of `distance_to()` when comparing distances (avoids the square root). Avoid dynamic dispatch (`call("fn")`, `get("prop")`, `has_method()`) and `await get_tree().create_timer(...)` in hot loops; use direct calls and delta accumulators. Avoid string concatenation with `+` in large loops; build a `PackedStringArray` and use `"".join(arr)`.
- **SRP exception (inlining):** in tight loops or `_physics_process()` running over hundreds of entities, keeping related calculations in one function is preferable to a chain of tiny function calls when the Profiler shows it matters.

### 6. Object pooling hygiene vs YAGNI & Packed*Array

- **Pooling heuristic:** the default (YAGNI) is `instantiate()` and `queue_free()`. More than 10 spawns/despawns per second is an initial heuristic for *evaluating* pooling, not a mandate to implement it. Base the final decision on the Profiler, memory allocations, and the complexity of resetting state, collision, and lifecycle.
- **Pool hygiene (anti-ghost collision and anti-orphan):** keep pooled nodes inside the SceneTree under one container (for example, `Game/ObjectPool`) instead of detaching them. When returning an entity to the pool:
  - `visible = false`
  - `process_mode = Node.PROCESS_MODE_DISABLED`
  - disable collision (`disabled = true` via `set_deferred`, or clear the collision layer/mask)
  - when taking it out again, reset all state (velocity, timers, HP, targets).
- **Packed*Array semantics (Godot 4.4+):** use `PackedVector3Array`, `PackedInt32Array`, and similar types for large numeric data so memory stays dense and cache-friendly. In Godot 4, Packed arrays are passed by reference between functions; call `.duplicate()` explicitly when you need an independent copy. Some built-in properties and methods return a copy of a Packed array rather than a reference to the internal property; mutating that result does not change the original until you assign it back.

### 7. Engine-native offloading & time-slicing

- **Spatial queries:** never write O(n²) nested loops in GDScript to check distances among hundreds of entities. Use the physics engine (`Area2D` / `Area3D`, `PhysicsDirectSpaceState2D` / `PhysicsDirectSpaceState3D` such as `intersect_ray()` and `intersect_shape()`), or a simple spatial grid / spatial hashing scheme that fits the simulation.
- **Batch rendering and visibility:** use `MultiMeshInstance3D` for hundreds or thousands of similar instances instead of many `MeshInstance3D` nodes. Use `VisibleOnScreenEnabler3D` to manage a target node's `process_mode`. Use `VisibleOnScreenNotifier3D` when you need manual control (for example, AI or animation logic) via `screen_entered` and `screen_exited`.
- **Staggered updates (time-slicing):** spread heavy logic (pathfinding, AI decisions) so not every entity runs in the same frame:

  ```gdscript
  if (Engine.get_physics_frames() + entity_id) % 10 == 0:
      _update_ai_decision()
  ```

### 8. Async loading, thread-safe save/load & threading

- **Avoid heavy synchronous loading and circular `preload()`:** avoid synchronous `load()` during active gameplay for large or uncached resources (already cached resources return without blocking). Use `ResourceLoader.load_threaded_request()` to load large scenes/assets in the background, or `preload()` up front for small assets. Avoid circular `preload()` (cross references between scenes/scripts that trigger parse/load errors); use `@export var scene: PackedScene` or `load()` for cross references.
- **WorkerThreadPool and data safety (anti-race):** use `WorkerThreadPool` for long pure-data computations or large save serialization/writes (`JSON.stringify()` + `FileAccess`) only when those operations cause measured spikes on the main thread.
- **Data ownership and synchronization:** give workers only data with a clear lifecycle and ownership — plain data snapshots with no live Node/Resource references. Do not mutate an `Array` or `Dictionary` a worker is using concurrently without proper synchronization (Mutex).
- **FileAccess and task lifecycle:** avoid concurrent writes to the same destination (queue or synchronize them), and handle errors and task lifecycle correctly (`wait_for_task_completion`, clean cancellation on exit).
- **SceneTree rule:** the SceneTree is not thread-safe. Workers must never access it directly; return results to the main thread through synchronization or `call_deferred()`.

### 9. Physics, material, shader & audio stutter prevention

- **Physics:** tighten collision layers and masks as much as possible. Use primitive shapes (`BoxShape3D`, `SphereShape3D`, `CapsuleShape3D`) for moving objects; avoid `ConcavePolygonShape3D` (trimesh).
- **Material and shader:** evaluate `material.duplicate()` by context (it can affect batching depending on material type, resource usage, and rendering path); consider shader instance uniforms for per-object variation. Pre-warm important materials and particles on the loading screen to reduce shader compilation stutter (new shader variants or pipelines can still trigger compilation).
- **Audio 3D:** for `AudioStreamPlayer3D` nodes that need distance limiting, set `max_distance` to a value greater than `0.0` (`0.0` disables the distance limit) and cap `max_polyphony`.

### 10. Escalation trigger & facade to GDExtension (Rust)

- **Profile first, no premature escalation:** start every feature in GDScript. Once Tier 1 and Tier 2 have been followed, treat more than 2–3 ms per frame in the Godot Profiler as a trigger to *evaluate* escalation to GDExtension (Rust), not as an obligation to migrate blindly.
- **Seam / facade pattern:** for potentially heavy systems (traffic simulation, mass AI, pathfinding, economy), wrap them behind a flat GDScript API: primitive IDs as inputs, a single `step(delta)` function, and signals or `Packed*Array` as outputs. Do not expose internal variables to the UI or other scenes.
- **Full delegation:** for FFI architecture, gdext memory safety, threading, and migration to Rust, follow the companion skill `gdext-rust-performance-migration`.

## Evidence discipline

- Read [evidence-and-assumption-control.md](references/evidence-and-assumption-control.md) before claiming that behavior exists, is implemented, is fixed, is faster, or is validated.
- Record material claims in [evidence-ledger-template.md](references/evidence-ledger-template.md) with claim, evidence, status, and next validation step.

## Quick audit checklist (GDScript)

### Tier 1 (required for every new or changed script)

- [ ] Scope kept: no refactoring of old files outside the task, no premature optimization.
- [ ] Public APIs, properties, parameters, return types, `Array[T]`, and `Dictionary[K, V]` are statically typed (`:=` is fine for locals with clear types), and data from `JSON.parse_string()` is converted safely at the boundary.
- [ ] No `get_node()` / `$Path`, `get_nodes_in_group()`, heavy uncached `load()`, or `print()` inside `_process()` / `_physics_process()`.
- [ ] Cached dynamic node references are safe from dangling references (`is_instance_valid()` / `tree_exiting`).
- [ ] Physics movement and `PhysicsDirectSpaceState2D/3D` access run in `_physics_process()`; inside physics callbacks, `add_child()` uses `call_deferred()`, collision state changes use `set_deferred()`, and `queue_free()` may be called directly.
- [ ] UI updates happen only via signals / dirty flags, and idle entities disable processing when they do not need callbacks.
- [ ] Node references and large caches in Autoloads are cleared with the scene lifecycle, signal lambdas connected to long-lived emitters cannot leak, and there are no unintentional orphan nodes without a clear lifecycle.
- [ ] No over-engineering (empty abstractions or Node bloat in the name of rigid SRP).

### Tier 2 (check for heavy systems / large scale)

- [ ] No `Array.has()` / `erase()` or O(n²) nested loops on the hot path; use physics queries or spatial grid/hashing instead.
- [ ] Object pooling is evaluated proportionally (> 10x/second heuristic, confirmed by the Profiler and lifecycle complexity); pooled nodes stay under a container in the SceneTree and have `visible`, `process_mode`, and collision disabled while idle.
- [ ] `Packed*Array` usage respects reference semantics (`.duplicate()` when a copy is needed) and the copy behavior of built-in properties.
- [ ] No circular `preload()`; `WorkerThreadPool` and `FileAccess` preserve data ownership, synchronization (Mutex / no concurrent file writes), and return results to the SceneTree via `call_deferred()`.
- [ ] Systems still above the evaluation threshold (> 2–3 ms/frame in the Profiler) are wrapped in the facade pattern and ready to be delegated to `gdext-rust-performance-migration`.
