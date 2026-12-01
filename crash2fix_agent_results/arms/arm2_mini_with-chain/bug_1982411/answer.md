## Anchoring frame
frame: #1
file:line: dom/base/Selection.cpp:2006
source line: MOZ_DIAGNOSTIC_ASSERT(startContent->IsInComposedDoc());

## Violated condition
proposition: `startContent->IsInComposedDoc()` is true when `Selection::SelectFrames()` is called from `Selection::Clear()` for each `mStyledRanges` entry.
reported failure: Assertion failure: startContent->IsInComposedDoc()
what the report's values imply: none given
what was invalid but not visible at the crash line: `aRange`'s start container was still non-null (`startContent`), but it was no longer in the composed document when `SelectFrames()` ran.

## Where it should have been established
file: dom/base/Selection.cpp
function: Selection::Clear(nsPresContext*, IsUnlinking)
line: 1519
why it fails: `Clear()` unregistered all ranges (`mStyledRanges.UnregisterSelection()`) before calling `SelectFrames()` to clear selection painting. Unregistering can occur during unlinking/teardown and may detach ranges from the composed doc, so `SelectFrames()` later sees a start container that is no longer `IsInComposedDoc()` and hits the diagnostic assert.

## Explanation
`removeAllRanges()` calls `Selection::RemoveAllRangesInternal()`, which calls `Selection::Clear()`.  In `Clear()`, we want to clear selection rendering by calling `SelectFrames(..., false)` for each stored range.
However, the old ordering first unregistered all ranges, and only then iterated them to clear frames; after unregistering, a range's boundary container can already be out of the composed document.  `SelectFrames()` assumes the start container is still in the composed doc and asserts on that assumption.

## Patch summary
Reorder `Selection::Clear()` to clear frame selection state first (call `SelectFrames` for each range) and only then unregister the ranges and clear the array.

## Where the patch executes
The change executes in `Selection::Clear()` immediately before the original `UnregisterSelection()` call. It runs while ranges are still registered (and thus before unregistering can detach/alter boundaries), so `SelectFrames()` is called in time.

## Why a fix at the crash site would not work
A guard inside `SelectFrames()` would only paper over the already-broken invariant and would skip clearing selection state for ranges that are still present in `mStyledRanges`. The correct fix is to preserve the invariant by not unregistering (and potentially detaching) ranges before the frame-clearing walk.

## Plan history
Hypothesis unchanged.
