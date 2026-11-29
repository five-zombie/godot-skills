# Evidence, assumptions, and claim control

Load this reference before claiming that a Godot behavior exists, is implemented, is fixed, is faster, or has been validated. It prevents intent, plausible code, or partial inspection from turning into an overconfident claim.

## Evidence hierarchy

Use the strongest available evidence:

1. Observed runtime behavior in Godot, a passing scene/integration test, a profiler capture, or an exported build check.
2. A relevant code path plus project configuration (`project.godot`, `.gdextension`, collision layers) and a passing focused test.
3. Code and configuration inspection without runtime validation.
4. Dependency or package metadata showing a capability may be available.
5. A user statement, issue description, or design intention.
6. Model inference or common practice.

Levels 1 and 2 can support `VERIFIED_IN_SCOPE` for a narrowly scoped claim. Level 3 usually supports `PARTIAL` or a carefully bounded implementation claim. Levels 4 through 6 do not prove that a runtime feature exists or works.

## Claim statuses

- `VERIFIED_IN_SCOPE`: direct evidence supports the exact claim within the inspected project scope.
- `CONTRADICTED_IN_SCOPE`: direct evidence in the inspected scope disproves the claim.
- `PARTIAL`: evidence supports only some scenes, platforms, engine versions, or conditions.
- `NOT_FOUND_IN_SCOPE`: the inspected scope was searched and the behavior or capability was not found.
- `UNKNOWN`: evidence is insufficient to decide, including uninspected paths.
- `ABSENT`: the inspected scope confirms the behavior is not present.

Do not use `NOT_FOUND_IN_SCOPE` when only one script or one search pattern was checked. Do not use `VERIFIED_IN_SCOPE` because a class name exists, an annotation appears, or a skill rule describes the intended behavior.

## Evidence gate

Before claiming that something exists, is implemented, is fixed, is faster, or has passed validation:

1. State the exact claim and its scope: scene, script, engine version, platform, and peer count where relevant.
2. Inspect the relevant scripts, scenes, project settings, dependencies, tests, and runtime signals.
3. Record the evidence source: `path:line`, command output, test name, profiler frame, or trace.
4. Assign one of the statuses above.
5. If evidence is incomplete, state the assumption and its impact.
6. Define the next validation step, or ask the user when missing information materially changes the design.

## Assumption ledger

```text
Assumption: The project runs on Godot 4.4 or newer.
Evidence: `project.godot` was not inspected; the skill only declares a 4.4+ target.
Status: UNKNOWN.
Impact: API names, physics interpolation, and AnimationTree parameters may differ.
Validation: Open `project.godot` and run the scene in the installed engine version.
```

Do not hide assumptions inside definitive language. If an assumption is low risk, proceed with it explicitly. If it changes architecture, physics safety, state ownership, or external side effects, stop at the decision point and ask.

## Claim wording

Prefer:

- "The interaction resolver is defined in the skill, but no scene log confirms the signal fires."
- "I changed the shutter collider state handling; the Godot scene test still needs to run."
- "The proposed design uses a 0.2 s reverse blend."
- "Frame-time improvement is unknown until a baseline profile is available."

Avoid:

- "Interactions work" when only a rule document was read.
- "Fixed" when the code changed but the failure scene was not replayed.
- "Faster" without before-and-after profiler captures.
- "Atomic" when only a transaction helper exists and no cancel case was tested.
- "Tested successfully" when no test was actually executed.

## Final review

Before finalizing, check every sentence that describes current state, completed work, compatibility, performance, correctness, or validation. Each sentence must either have evidence, be marked as an assumption or proposal, or be rewritten as an explicit unknown.
