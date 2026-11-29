---
name: gdext-rust-performance-migration
description: Strict rules for FFI performance, memory and ownership safety, multithreading, and migration discipline for GDExtension Rust (gdext) in Godot 4.4+ projects. Use this skill whenever you write or review Rust under rust/, touch .gdextension configuration, work across a GDScript-to-Rust boundary, or migrate a profiler-proven hot path to Rust.
metadata:
  short-description: "Migrate profiler-proven Godot bottlenecks to GDExtension Rust safely"
---

# GDExtension Rust (gdext) Performance & Migration (Godot 4.4+)

## Purpose and scope discipline

- Maximize hot-path performance (mass simulation, pathfinding, spatial queries, procedural generation) by minimizing FFI boundary crossings, preventing panics and memory leaks in gdext, and keeping the migration from GDScript smooth.
- Target version: Godot 4.4+ with godot-rust (gdext).
- Scope discipline: use this skill only for the `rust/**` folder, `.gdextension` configuration, or hot paths already measured at more than 2–3 ms/frame in the Godot Profiler. For everyday GDScript, follow the GDScript performance skill.
- Core principle: **Rust migration is justified by measured performance improvement, not by language preference.** Do not move GDScript code to Rust merely because Rust is assumed to be faster. A migration must deliver measurable end-to-end improvement without sacrificing correctness, memory safety, or maintainability.

## 1. Division of work: GDScript vs Rust

**GDScript (orchestrator / glue):**

- UI/HUD.
- Scene transitions.
- Signals.
- Animation.
- Input handling.
- Cutscenes.
- Prototyping.

**GDExtension Rust (compute engine):**

- Mass simulation (NPCs, traffic, economy).
- Pathfinding (A*/flow fields).
- Spatial hashing.
- Heavy physics/math calculations.
- Procedural generation.
- Numeric operations proven to be bottlenecks.

**Communication pattern:**

GDScript calls one `step`/`tick` function per frame on the Rust manager, then reacts only to batched results or important events.

Prefer this pattern for mass simulation, but do not force one FFI call per frame when transfer size, update frequency, or synchronization cost makes it more expensive.

**Principles:**

- GDScript owns orchestration and scene integration.
- Rust owns heavy computation and internal state management.
- Do not move the entire game logic to Rust without a technical reason.
- Keep responsibility boundaries clear so migration does not make the system harder to maintain.

## 2. Golden rules of FFI & data marshalling

### Batch FFI (default: one call per frame)

Keep the state of all entities inside Rust structs (`Vec<T>`) and default to a single batch call per frame/tick:

```gdscript
rust_sim.step_simulation(delta)
```

Do not call Rust functions inside a GDScript loop for hundreds of entities (chatty FFI) when the operation can be batched.

**Rules:**

- Minimize FFI boundary crossings on the hot path; batch operations for mass data instead of calling Godot functions per entity.
- Treat one batch call per frame as the default for simulation, not a law: revisit it if transfer size, update frequency, or synchronization cost makes several smaller calls cheaper. Use profiling to decide.
- Avoid sending the entire state when only a small part of the data changes.
- Separate update frequencies according to subsystem needs.

### Transfer data via Packed*Array

For mass data transfer across FFI, use:

- `PackedFloat32Array`
- `PackedVector3Array`
- `PackedInt32Array`

Avoid `Array` or `Dictionary` for mass numeric transfer when a Packed array fits better.

In Rust, read the data as a slice provided by godot-rust (`array.as_slice()`) to avoid per-element Variant conversion. Treat this as a borrowed slice view, not a guarantee of zero-copy ownership.

**Additional rules:**

- Use `as_mut_slice()` if the API and binding version you use provide suitable mutable access.
- Packed arrays use copy-on-write semantics; do not assume a slice access is free of locking, borrowing, or copy-on-write costs.
- Avoid accessing or modifying the same Packed array from multiple threads simultaneously without proper synchronization.
- Do not hold slice access or guards longer than necessary.
- For data to be processed in parallel, consider copying it once into a Rust-owned structure if the Packed array's lifetime or thread-safety does not fit.

### Batch MultiMesh updates with `set_buffer()`

Do not loop over:

```gdscript
multimesh.set_instance_transform(i, xform)
```

hundreds or thousands of times from Rust when the whole transform set can be sent with `set_buffer()`.

Write all data into one `PackedFloat32Array` and send it at once using:

```rust
multimesh.set_buffer(&buffer)
```

**Basic size per instance:**

- 3D transform: 12 floats.
- 2D transform: 8 floats.

**Important:** these sizes apply to transforms only. If the MultiMesh enables color or custom data, the buffer size changes:

| Configuration | 2D | 3D |
|---|---:|---:|
| Transform | 8 | 12 |
| Transform + Color | 12 | 16 |
| Transform + Custom Data | 12 | 16 |
| Transform + Color + Custom Data | 16 | 20 |

Make sure that:

- Float order matches Godot's `Transform2D` or `Transform3D` format.
- Color and custom data are included only when the related feature is enabled.
- Buffer length matches the instance count and MultiMesh configuration.
- The buffer format is verified against the documentation for the Godot version in use.

### FFI type consistency (i32/i64 & f32/f64)

**Integers:**

- GDScript `int` and Godot Variant both use signed 64-bit integers.
- godot-rust does not implement `ToGodot`/`FromGodot` for `u64`, so `u64` cannot be used in `#[func]` parameters or return types. Avoid exposing `usize` as an FFI API contract as well.
- Use `i32` or `i64` for IDs and indices in `#[func]` signatures, then convert safely inside Rust with `usize::try_from(id)`.
- Handle negative values and overflow explicitly.

**Floats:**

- Use types that match the Godot API representation and the engine's precision configuration.
- Use `f32` for positions, vectors, `PackedFloat32Array`, and other single-precision numeric data.
- Use `f64` for `INode::process()` / `INode::physics_process()` delta parameters (gdext exposes delta as `f64`) and for high-precision values such as timestamps or currency.
- Do not assume all Godot vectors always use f32.
- Be aware of custom double-precision Godot builds, which can affect the `real` type, data representation, and API compatibility.
- Do not cast f64 to f32 without considering precision loss.

Verify every type exposed through `#[func]` against the godot-rust version in use.

## 3. Rust memory, ownership & gdext safety

### Data-oriented design & zero-allocation hot loop

Store entity data in dense structures:

- Flat `Vec<T>`.
- Struct of Arrays (SoA).
- A lightweight ECS such as `hecs`.

The goal is better CPU cache locality and lower data-access overhead.

**Zero-allocation hot loop:**

Avoid unnecessary heap allocation inside the hot loop. Allocate buffers once up front with `with_capacity()` or `reserve()`, then use `.clear()` to empty them while retaining capacity.

**Important notes:**

- `Vec::new()` does not immediately perform a heap allocation.
- `HashMap::new()` also does not immediately perform a heap allocation.
- `String::from()` may allocate heap memory depending on its contents.
- `Vec::push()` may allocate when capacity is insufficient.
- `HashMap::insert()` may allocate when capacity is insufficient.
- `String` may reallocate as its capacity grows.

Track actual allocations and capacity growth, not just the presence of a constructor call.

**Rules:**

- Avoid repeated allocation and deallocation in the hot loop.
- Reuse buffers.
- Use `with_capacity()` when the expected data size is known.
- Avoid unnecessary cloning of large data.
- Do not sacrifice correctness just to avoid a small allocation.
- Do not retain excessively large buffer capacity without a reason, since it increases memory usage.

### Limits of `#[var]` and `#[export]` (anti-over-exposure)

Keep simulation state and buffers as plain Rust fields without Godot attributes.

Use only:

- `#[export]` for small configuration parameters (scalars/enums).
- `#[var]` for lightweight telemetry that genuinely needs to be read from Godot.

The goal is to avoid serialization, synchronization, and unnecessary exposure of internal state.

Do not expose internal buffers, large collections, or simulation state merely for debugging convenience. Provide dedicated snapshot or telemetry methods instead.

### Anti-`.unwrap()` / anti-panic at the FFI boundary

A panic inside a GDExtension can corrupt game execution or the Godot Editor.

Do not use `.unwrap()` or `.expect()` on the hot path or at the FFI boundary without strong invariant guarantees.

Handle errors with:

- `if let Some(...)`
- `match`
- `Result`
- `Option`
- `godot_error!()` when appropriate
- A safe fallback when the operation fails

**Additional rules:**

- Do not rely on panics as a control-flow mechanism.
- Do not assume every panic can be recovered safely.
- Do not use `catch_unwind` as a substitute for proper error handling design.
- Validate FFI inputs before entering computation.
- Handle out-of-bounds indices, invalid IDs, and malformed data explicitly.
- Make sure an error does not leave simulation state half-updated.

### Prevent re-entrancy panic (`bind_mut` + signal)

Do not call `emit_signal()` while a Rust function holds `&mut self` if a GDScript handler could call back into the same Rust object. That can trigger a `BorrowMutError` panic.

Collect events into a temporary `Vec` during the tick, then:

- Return them to GDScript as a return value.
- Emit them after the mutable borrow is released.
- Use `call_deferred()` when it fits the lifecycle needs.

**Additional rules:**

- Do not hold `GdRef` or `GdMut` longer than necessary.
- Release bind guards before calling external code that may re-enter.
- Do not assume every `emit_signal()` is automatically dangerous; evaluate whether callbacks run immediately or are deferred.
- Avoid callbacks that access the Rust object again while a mutable borrow is active.

### Bypass nodes & anti orphan-node leaks

Avoid storing `Gd<Node>` in Rust for every simulation entity. Store only a `u32`/`i32` (`EntityId`) in the compute engine.

If you must hold a `Gd<Node>` that GDScript may `queue_free()`, check `node.is_instance_valid()` before use.

**Ownership:**

- Unlike `RefCounted`, a Node is not automatically freed when a `Gd<Node>` is dropped in Rust.
- Avoid `Gd<Node>::new_alloc()` from the Rust side.
- If you must create a Node with `new_alloc()`, add it to the SceneTree or clean it up explicitly with `free()`/`queue_free()`.
- Do not use a Node after its instance becomes invalid.
- Do not assume `Gd<T>` always keeps the Godot object alive.
- Use `InstanceId` or another suitable identification mechanism when referencing an object without retaining ownership.

Keep Node lifecycle separate from simulation data lifecycle.

## 4. Multithreading, tick rate & build profile

### Safe multithreading (rayon)

Use Rayon (`par_iter_mut()`) for heavy parallel computation only on pure Rust data:

- `Vec<T>`
- `f32`
- `glam::Vec3`
- Other Rust-owned, thread-safe data structures

Never touch `Gd<Node>` or non-thread-safe Godot APIs from worker threads.

**Additional rules:**

- Do not access the SceneTree from worker threads.
- Do not call non-thread-safe Godot rendering or physics APIs from workers.
- Do not share mutable state without proper synchronization.
- Make sure data structures satisfy the required `Send`/`Sync` bounds.
- Use the main thread for interaction with Godot objects unless a specific API explicitly supports thread use.
- Do not assume all godot-rust APIs are safe from worker threads.

### Separate tick frequencies

Even when running in Rust, keep heavy ticks separate:

- Movement/interpolation on the physics frame (60 Hz).
- Re-pathfinding or AI decisions on a low-frequency tick (5–10 Hz), staggered.

Do not run every system at the same frequency when it is unnecessary.

**Additional rules:**

- Match tick rate to gameplay needs.
- Avoid running heavy calculations every physics frame if the result does not need updating that often.
- Use an accumulator for fixed-timestep simulation when needed.
- Separate simulation ticks from render interpolation.
- Watch Godot's physics interpolation so transform updates do not cause visual jitter.
- Do not alter simulation results just to accommodate rendering.
- Use profiling to determine the optimal frequency.

### Worker thread backpressure

If simulation runs asynchronously, make sure worker results do not accumulate without bound.

Use a suitable mechanism:

- Bounded channel.
- Latest-result-wins.
- Drop stale results.
- Batch results.
- Cancellation for work that is no longer relevant.

Do not use an unbounded channel for frame-by-frame data streams with no capacity limit.

Choose the backpressure policy based on system needs:

- Deterministic simulation must not drop events arbitrarily.
- Visual updates can use latest-result-wins when older results are no longer relevant.
- Important events need a delivery mechanism that does not lose data.

### Clean thread shutdown

If you run background threads or channels in Rust, stop workers cleanly on `exit_tree` or the corresponding lifecycle shutdown so hot reload and process exit do not hang. Treat `Drop` only as a last-resort guard, not as the primary lifecycle.

Use:

- Cooperative cancellation.
- Atomic flags.
- Shutdown messages through a channel.
- `join()` to ensure workers have actually finished.

**Warning:**

Do not perform a blocking `join()` on the main thread while a worker may still be waiting for a callback, resource, or response from the main thread. That can deadlock or hang.

**Additional rules:**

- Workers must be able to stop without waiting for the main thread.
- Make sure workers do not access resources after those resources are destroyed.
- Do not hold a lock while waiting for workers to finish.
- Ensure all workers finish before the resources they use are destroyed.
- `Drop` is not a substitute for explicitly designed lifecycle shutdown.
- Avoid static/global threads with no shutdown mechanism.
- Test process exit, scene transitions, and hot reload.

### Dev build optimization in Cargo.toml

Debug Rust builds are very slow, but setting high optimization on your own code slows incremental compilation. Use the standard gamedev configuration:

```toml
[profile.dev]
opt-level = 1

[profile.dev.package."*"]
opt-level = 3
```

This gives heavier dependencies such as godot, glam, and rayon higher optimization without forcing the whole application to compile at the highest optimization level.

**Notes:**

- Dependency optimization can increase incremental compile time.
- Do not assume opt-level 3 is always faster for every workload.
- Compare benchmarks between development and release profiles.
- Do not treat debug benchmarks as representative of production performance.

## 5. Migration & workflow discipline

### Separate Cargo workspace (core vs gdext)

**game_core:**

- 100% pure Rust.
- Simulation.
- Pathfinding.
- Spatial grid.
- Math algorithms.
- No dependency on the godot crate.
- Fast unit tests and benchmarks via `cargo test` and Criterion.

**game_gdext:**

- A thin glue layer.
- `#[derive(GodotClass)]`.
- Connects `game_core` to Godot.
- Manages lifecycle and Godot API interaction.
- Handles FFI and data marshalling.

**Rules:**

- Do not put core simulation logic in `game_gdext` if it can live in `game_core`.
- Do not make `game_core` depend on SceneTree or Godot objects.
- Avoid coupling compute algorithms to engine APIs.
- Validate algorithms with unit tests before testing Godot integration.
- Use benchmarks to measure performance.

### Isolate the Rust folder (`.gdignore`)

- Keep the Rust workspace outside the Godot project root when possible (for example, `project/rust/` alongside `project/game/`).
- If the Rust folder must live under `res://`, place an empty `.gdignore` file in `rust/` so the editor does not scan `target/` and freeze.

### Hot reload & API version pinning

- Set `reloadable = true` under `[configuration]` in the `.gdextension` file to support hot reload, and avoid static/global threads that cannot be unloaded.
- Pin the `godot` crate version/API feature in `Cargo.toml` (`api-4-x` or `api-custom`).
- Keep `compatibility_minimum` and the `[libraries]` debug/release paths per target OS in `.gdextension` in sync with the build.

### Gradual migration (parity check)

- Keep the old GDScript implementation behind a facade (for example, `@export var use_rust_backend: bool`) while verifying result accuracy and comparing frame time in the Godot Profiler.
- Remove the GDScript version only after parity and measured improvement are confirmed.

### No `#[class(tool)]` for heavy simulation

Run simulation classes runtime-only. Marking them as `tool` risks taking down the entire Godot Editor on a memory bug or panic.

### Godot-standard logging

Use `godot_print!`, `godot_warn!`, and `godot_error!` instead of `println!` so messages appear in Godot's Output panel on every platform.

## Evidence discipline

- Read [evidence-and-assumption-control.md](references/evidence-and-assumption-control.md) before claiming that behavior exists, is implemented, is fixed, is faster, or is validated.
- Record material claims in [evidence-ledger-template.md](references/evidence-ledger-template.md) with claim, evidence, status, and next validation step.

## Quick audit checklist (GDExtension Rust)

- [ ] GDScript ↔ Rust communication uses batched FFI (one `step` call per frame as the default) and Packed*Array with `as_slice()`.
- [ ] MultiMesh updates use `set_buffer(&packed_float32_array)` in one FFI call, not a loop of `set_instance_transform()`.
- [ ] FFI types are correct: `i32`/`i64` for IDs and indices in `#[func]`, `f32` for vectors/Packed*Array, `f64` for delta and high-precision values.
- [ ] No allocation churn or `.unwrap()` in the hot loop or at the FFI boundary; buffers are preallocated with `with_capacity()` and reused.
- [ ] Simulation state stays in plain Rust fields, not over-exposed through `#[var]` / `#[export]`.
- [ ] No re-entrancy panic: `emit_signal()` is not called while `&mut self` is held and could callback into the same object.
- [ ] No dangling or orphan `Gd<Node>`; `new_alloc()` is avoided or explicitly freed with `free()` / `queue_free()`.
- [ ] rayon / worker threads process only pure Rust data and shut down cleanly with `join()` on `exit_tree` or lifecycle shutdown.
- [ ] Workspace is split (`game_core` vs `game_gdext`), `target/` is hidden by `.gdignore`, `[profile.dev.package."*"] opt-level = 3` is active, `reloadable = true` and pinned API config are set, and heavy simulation classes do not use `#[class(tool)]`.
