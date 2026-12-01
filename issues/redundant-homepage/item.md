---
created: 2026-12-01
updated: 2026-12-01
type: chore
status: done
priority: normal
lane: unlaned
closed: 2026-12-01
---

# Cargo warns redundant_homepage on every build

## Problem

Cargo 1.100 warns `redundant_homepage` on every build of every crate in this workspace: the workspace sets
`homepage` to the same URL as `repository`, and the member crates inherit it. The warning is noise in every gate
and release log.

## Done when

- `homepage` is removed where it only repeats `repository` (workspace and member manifests), and no build warns
  `redundant_homepage`.
- Nothing that reads `homepage` regresses: the cargo-dist plan / Homebrew formula still carries a homepage URL
  (cargo-dist falls back to `repository`; verify), `dist generate --check` passes where the repo uses it, and
  `shipshape audit` does not lose a readiness point.
- Green gate passes.

## Resolution

### 2026-12-01T06:34:56Z · @issuectl

Removed package homepage (it repeated repository). Cargo 1.100 no longer warns redundant_homepage. dist plan output and the generated Homebrew formula are byte-identical before/after (cargo-dist falls back to repository for the formula homepage); dist generate --check passes; shipshape audit core stays complete with an unchanged gap list. Trade-off: dist generate/plan now prints a WARN suggesting a homepage, though the formula still carries one.
