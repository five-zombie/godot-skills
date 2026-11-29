# Evidence ledger

Use this template for claims about existing Godot behavior, completed changes, performance, compatibility, correctness, and validation. Replace the example rows with the actual scene, script, engine version, and command output.

| Claim | Evidence | Status | Validation |
| --- | --- | --- | --- |
| The interaction resolver emits contact events in the inspected scene | `resolver.gd` defines `contact_impulse`, but no runtime scene log was captured | PARTIAL | Run the scene and record the signal output |
| NPC queue slots are not yet exercised in a Godot scene | No scene file or test log references `slot_released` | UNKNOWN | Build a queue scene and log slot claims |
| Frame time improvement is unknown without a baseline profile | No before-and-after Godot Profiler capture is attached | UNKNOWN | Collect baseline and comparison profiles |
| The RPC authority contract is proposed for this project | Only the skill rule exists; no project `@rpc` script was inspected | UNKNOWN | Inspect RPC annotations and run a two-peer scene |

## How to use

1. Write one row per material claim, not per file.
2. Keep the scope narrow: name the scene, script, engine version, and platform.
3. Attach the actual evidence: `path:line`, command output, test name, profiler frame, or trace.
4. Choose one status: `VERIFIED`, `VERIFIED_IN_SCOPE`, `CONTRADICTED_IN_SCOPE`, `PARTIAL`, `NOT_FOUND_IN_SCOPE`, `ABSENT`, or `UNKNOWN`.
5. Define the next validation step. If the claim is definitive, promote it only after runtime evidence exists.

See [evidence-and-assumption-control.md](evidence-and-assumption-control.md) for the hierarchy and claim wording rules.
