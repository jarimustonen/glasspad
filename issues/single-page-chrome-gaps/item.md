---
created: 2026-11-29
updated: 2026-11-29
type: bug
status: open
priority: normal
lane: unlaned
---

# Theme control can cover full-width content at mid widths; unnamed hosted space bar shows only the page name

## Problem

Two gaps were noticed by workers while building and releasing the top-bar chrome (0.21.0–0.21.1):

1. **Theme control over content between phone and desktop widths.** Single-page spaces show the
   System / Light / Dark control in a corner; at widths below about 600 px it moves into its own strip
   (0.21.1). Between roughly 600 and 920 px the corner control can float over a full-width HTML artifact's
   own content (for example a page whose header or first row spans the whole width).
2. **Unnamed hosted space.** A hosted space without a name shows only the page name in the bar, so the bar
   gives no sense of which space it is (or reads as if the page name were the space).

Neither has been confirmed against the current build; verify both first.

## Done when

- Both are reproduced (or shown not to occur) with screenshots at representative widths.
- If reproduced: the theme control never covers artifact content at any width, and an unnamed hosted space's
  bar reads sensibly; layout at phone and desktop widths otherwise unchanged.
- Gate and the repository's security test pass.
