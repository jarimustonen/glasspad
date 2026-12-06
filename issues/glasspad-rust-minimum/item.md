---
created: 2026-12-06
updated: 2026-12-06
type: bug
status: open
priority: normal
lane: unlaned
---

# Declare and test the minimum supported Rust version

## Description

The documented dependency floor is Rust 1.86, but Glasspad itself uses let chains in build.rs and does not compile on that version. Verify the supported minimum for the locked workspace, declare it in Cargo and documentation, and enforce it in contribution CI without changing the release or deploy workflows.
