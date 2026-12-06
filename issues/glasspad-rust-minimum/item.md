---
created: 2026-12-06
updated: 2026-12-06
type: bug
status: fixed
priority: normal
lane: unlaned
closed: 2026-12-06
---

# Declare and test the minimum supported Rust version

## Description

The documented dependency floor is Rust 1.86, but Glasspad itself uses let chains in build.rs and does not compile on that version. Verify the supported minimum for the locked workspace, declare it in Cargo and documentation, and enforce it in contribution CI without changing the release or deploy workflows.

## Acceptance Criteria

- [x] Cargo declares Rust 1.88.0 for the workspace and its publishable package; source-build docs state the same minimum.
- [x] A separate contribution CI job derives its exact toolchain from the workspace manifest; the stable gate and release and deploy workflows are unchanged.

## Tests Run

- [x] On Linux, Rust 1.88.0 passed the locked all-target workspace check and all 587 workspace tests. Cargo on Rust 1.86.0 rejected Glasspad based on its declared minimum.
- [x] Stable formatting, Clippy, workspace tests, and package verification via publish dry-run passed.
- [x] The isolated security suite reached the final Wave 2a success line (non-loopback LAN checks skipped); the Shipshape readiness core was complete.

## Resolution

### 2026-12-06T04:40:44Z · @issuectl

The root package inherits Rust 1.88.0 from the workspace. Contribution CI derives the exact compiler from that declaration and checks and tests the committed lockfile. On Linux, rustc 1.88.0 (6b00bc388 2025-06-23) passed both gates, and Cargo on Rust 1.86.0 rejected the package before compilation. No release or deploy changes.
