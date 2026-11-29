---
created: 2026-11-29
updated: 2026-11-29
type: chore
status: done
priority: normal
lane: unlaned
closed: 2026-11-29
---

# project-canon doctor fails §24: deferrals name closed or missing issues

## Problem

`project-canon doctor` fails canon §24 ("a stated blocker is re-verified, never inherited") in this
repository. Each finding is a deferral phrase that names an issue which is missing or no longer open:

<!-- canon:s24-allow: quoted doctor output naming the findings this issue resolved, not a deferral. -->
- deferral at issues/hosted-submit-return-broken/item.md:34 names unresolved local issue "read-only"
- deferral at issues/publish-update-in-place/assessment.md:12 names unresolved local issue "pre-existing"

Some are probably stale (the owning issue was closed or renamed and the comment still defers to it), some
are historical text (released CHANGELOG sections, test fixtures) and some may be ordinary prose that only
looks like an `<slug> issue` reference.

## Done when

- Each finding is resolved by what is true now: a stale deferral is removed (work done) or re-pointed to an
  open local owner (filed if real and missing, unlaned); historical or example text is annotated with
  `canon:s24-allow: <reason>` as the canon prescribes; prose that the detector misreads is rephrased only if
  that reads as well, otherwise reported as a detector false positive.
- `project-canon doctor` passes §24 here.

## Result

Both findings were in closed issues, and neither described pending work:

<!-- canon:s24-allow: quotes the misread phrases this issue resolved, not a deferral. -->
- `hosted-submit-return-broken/item.md:34`: the detector read the heading "Scope of THIS issue: READ-ONLY
  analysis" as a deferral to an issue named "read-only". This was a false positive, fixed by rewording the
  heading to "Scope: read-only analysis".
- `publish-update-in-place/assessment.md:12`: this row of a historical review table deferred the fsync-divergence
  work to a follow-up. That follow-up was filed as `materialize-space-durability` and is
  done. The row is annotated `canon:s24-allow` rather than rewritten. The annotation had to go inside the
  row itself: an HTML comment on the line just above the table did not suppress the finding.
- The quoted findings above are annotated as quoted doctor output.

`project-canon doctor .` passes §24 (summary: 9 ok, 0 fail).
