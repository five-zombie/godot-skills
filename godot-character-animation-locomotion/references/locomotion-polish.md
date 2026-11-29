# Locomotion polish

Load when movement feels floaty, snappy, jittery, or out of sync with physics.

## Acceleration and turning

- Drive speed with acceleration/deceleration curves rather than instant velocity changes.
- Add a `TURN` state for large direction changes instead of sliding while facing the old direction.
- Scale turn rate by speed: fast turns at standstill look natural, fast turns at full run look unstable.

## Idle and micro-motion

- Blend two or more idle cycles with a slow parameter to avoid a frozen pose.
- Keep idle subtle; large idle motion fights interaction alignment.
- Pause breathing/blink layers during `MOUNT`, `CARRY`, and dialogue holds where focus should be elsewhere.

## Jitter and sync

- Smooth animation parameters with delta-based exponential interpolation, not fixed per-frame steps.
- Keep physics movement in `_physics_process()` and animation parameter updates in the same frame cadence to avoid double-stepping.
- If using physics interpolation, do not also interpolate the same transform in animation; choose one path.
- Clamp root/suspension offsets from surface response so rough ground reads as bumps, not teleporting.

## Interaction integration

- On `APPROACH`, transition to a decelerating walk, then `TURN`, then a brief hold before the interaction animation.
- On `RELEASE`, return to locomotion through the reverse blend; do not snap to `IDLE`.
- Disable idle AI/animation processing while `ACTIVE` per the interaction skill, and restore on release.

## Checklist

- [ ] Speed changes use acceleration/deceleration curves.
- [ ] Large turns use a dedicated state with speed-scaled turn rate.
- [ ] Idle variation is subtle and paused during focused interactions.
- [ ] Parameter smoothing is delta-based; no double interpolation.
- [ ] Release returns through reverse blends, not a jump.
