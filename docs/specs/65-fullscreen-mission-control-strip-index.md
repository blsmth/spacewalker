---
ticket: "#65"
title: "Fullscreen Spaces break the structural desktop-button index vs. userIndex assumption"
agent: go-engineer
repo: blsmth/spacewalker
started: 2026-08-26T17:09:19Z
mode: dispatch
---

## Issue #65: Fullscreen Spaces break the structural desktop-button index vs. userIndex assumption

## Summary

Mission Control's Spaces Bar shows one thumbnail button per Space **including fullscreen ones**
(they render as tiles in the bar just like normal desktops). But `Reconciler.resolve` explicitly
excludes fullscreen Spaces from `userIndex`:

```swift
let spaces: [ResolvedSpace] = display.spaces.compactMap { raw in
  guard !raw.isFullscreen else { return nil }  // fullscreen apps aren't nameable Spaces
  ...
}
```

`MissionControlMatching`/`MissionControlOverlay` number desktop buttons purely structurally (left-
to-right position in the Spaces Bar, `index + 1`), then look that number up as `userIndex` via
`MissionControlRowResolution`/`MissionControlOverlayGeometry.spacesByDisplayAndIndex`. The moment a
user has any fullscreen Space, the structural button index `N` and `userIndex` `N-1` diverge: a
fullscreen Space at structural position 2 pushes every subsequent desktop's structural index one
higher than its `userIndex`, so labels would be drawn one (or more) positions off from where they
belong.

## Status

**Plausible, not confirmed.** No fullscreen Space exists on the machine this was found on, so the
actual real-world button shape (does a fullscreen Space's button look different/omittable somehow?
does Mission Control number them at all?) is unverified — this needs someone with an actual
fullscreen app Space to check the live AX tree (see `scripts/dump-mc-ax.swift`) and confirm the
shape before fixing.

## Origin

Found during PR #63's second review while auditing `MissionControlOverlay`'s row→Space resolution
(see `docs/specs/23-multi-display.md`'s "Deviations, round 3" section). Pre-existing on `main`
before that branch — not introduced by it, and deliberately not fixed as part of that PR to avoid
shipping an unverified fix for an unverified shape.

## Suggested next step

Capture a live AX dump (`scripts/dump-mc-ax.swift`) on a machine with at least one fullscreen
Space open, and compare the structural button count/order against `Reconciler`'s `userIndex`
count/order for that display before choosing a fix (e.g. numbering fullscreen tiles too and
filtering them back out, vs. some other structural signal to skip them during matching).

## Deviations

The suggested next step (capture a live AX dump with a real fullscreen Space open) was not done —
this pass had no access to a machine with a fullscreen Space to open. It turned out to be
unnecessary: PR #66 (merged after this issue was filed, "Fix fullscreen switching, correct release
docs, and enforce the CI lint gate") already added exactly the structural signal this issue asked
for, for an unrelated bug (`SwitchPlanner`'s ⌃←/→ hop-count miscounting across fullscreen tiles).
`Reconciler.resolve` now assigns every `ResolvedSpace` a `stripIndex` — "0-based position in this
display's full Mission Control strip, *counting* fullscreen tiles" — alongside `userIndex`, live-
documented as exactly the coordinate ⌃←/→ (and, by the same reasoning, Mission Control's own
Spaces Bar) uses.

That made this issue's fix mechanical rather than exploratory: `MissionControlOverlayGeometry
.spacesByDisplayAndIndex` and `MissionControlRowResolution.resolve` were keying their (display,
structural-button-index) → `ResolvedSpace` lookup by `userIndex`; both now key by `stripIndex`
instead. A structural button that lands on a fullscreen tile itself now correctly misses the
lookup (there is no `ResolvedSpace` for a fullscreen tile) rather than either being silently
dropped or — the actual bug — misattributed to the next nameable Space's name.

No live AX capture was performed to confirm Mission Control numbers fullscreen tiles' buttons the
same structural way as regular desktops; this fix assumes the existing "N is a button's left-to-
right structural position" model already used for every other row (`MissionControlMatching
.numbered`) applies uniformly, which is the same assumption `stripIndex` itself already relies on
via `Reconciler.resolve`'s `for (stripIndex, raw) in display.spaces.enumerated()`, and is
consistent with Mission Control visibly rendering one tile per Space, fullscreen included (the
premise this issue was filed on). Two regression tests
(`MissionControlOverlayGeometryTests.testSpacesByDisplayAndIndexIsKeyedByStripIndexNotUserIndexAcrossAFullscreenSpace`
and `MissionControlRowResolutionTests
.testResolveMapsStructuralButtonNumberAcrossAFullscreenSpaceByStripIndex`) pin the fixed behavior
against synthetic fixtures shaped like `[Desktop 1, fullscreen, Desktop 2]`.
