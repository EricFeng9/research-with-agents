# <Hardware or runtime> adaptation

Optional. Use when execution requires platform-specific changes. Save the guide in `documents/environments/`.

## Target and dependencies

Record target devices, runtime versions, package constraints and reference implementation.

## Changes

Describe device selection, operator substitutions, precision policy and distributed behavior as applicable.

Example — Replace a platform-specific fused operation with an equivalent framework implementation. Keep inputs and evaluation settings fixed.

## Verification

Define the reference outputs, numerical tolerances, performance measurements and rollback path. Link actual tests and report limitations.
