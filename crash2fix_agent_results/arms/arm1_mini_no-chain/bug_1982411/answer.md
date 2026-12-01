## Anchoring frame
frame: #1
file:line: dom/base/Selection.cpp:2006
source line:   MOZ_DIAGNOSTIC_ASSERT(startContent->IsInComposedDoc());

## Violated condition
proposition: In Selection::SelectFrames(), `startContent` (from `aRange.GetMayCrossShadowBoundaryStartContainer()`) is in the composed document at the moment we attempt to update its frames.
reported failure: Assertion failure: startContent->IsInComposedDoc(), at /builds/worker/checkouts/gecko/dom/base/Selection.cpp:2006
what the report's values imply: none given
what was invalid but not visible at the crash line: the selection range's start container was a content node that had been disconnected from the composed document, even though the range was still present in `mStyledRanges` during Selection::Clear().

## Where it should have been established
file: dom/base/Selection.cpp
function: mozilla::dom::Selection::Clear
line: 1524
why it fails: Clear() calls SelectFrames(..., false) on every stored styled range without first ensuring that the range's containers are still in the composed document; SelectFrames only verifies the composed document pointer matches `GetDocument()`, which can still be true even if the start container has been removed from the composed tree.

## Explanation
removeAllRanges() calls RemoveAllRangesInternal(), which calls Clear(). Clear() iterates existing `mStyledRanges` and deselects each range by calling SelectFrames(). For a range whose start container node has been removed from the composed document but not yet removed/invalidated in the selection's internal range list, SelectFrames reaches the assertion that the start container is in the composed doc and crashes.

## Patch summary
Treat a range whose start container is no longer in the composed document as having no frames to update, and return early from SelectFrames instead of asserting.

## Where the patch executes
The new guard runs in Selection::SelectFrames() immediately after computing `startContent` and before any attempt to access frames or iterate content, i.e. before the first point the function assumes the node is still in the composed document; it runs in time to avoid the crash.

## Why a fix at the crash site would not work
A fix at the crash site is correct because the crash site is exactly where we first rely on `startContent->IsInComposedDoc()`; turning this into an early-return preserves the existing behavior of “do nothing” when ranges no longer correspond to the current document state.

## Plan history
Hypothesis did not change.
