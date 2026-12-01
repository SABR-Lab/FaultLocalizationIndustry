## Anchoring frame
frame: #1
file:line: dom/base/Selection.cpp:2006
source line:   MOZ_DIAGNOSTIC_ASSERT(startContent->IsInComposedDoc());

## Violated condition
proposition: In `Selection::SelectFrames`, `startContent`, which is `aRange.GetMayCrossShadowBoundaryStartContainer()`, was in a composed document. It was not.
reported failure: Assertion failure: startContent->IsInComposedDoc()
what the report's values imply: `Selection::Clear` called `SelectFrames` for a range still registered in the selection, during `removeAllRanges()` from JS. The range's cross-shadow-boundary start container was no longer connected.
what was invalid but not visible at the crash line: The early guard at line 1960 tests `aRange.GetComposedDocOfContainers()`, which is `mStart.GetComposedDoc()`. That is the regular start boundary, not the cross-shadow-boundary start container that line 2006 asserts on. For a cross-shadow-boundary range the two can differ. The regular start can still be in the document while the cross-shadow start is in a tree that has been disconnected.

## Where it should have been established
file: dom/base/Selection.cpp
function: Selection::SelectFrames
line: 1958
also touched: none
why it fails: The "range is no longer in this document, do nothing" guard checks only `mStart`'s composed document. When the cross-shadow-boundary start container has been disconnected but `mStart` is still in the document, the guard passes. The code then reaches the assert on a disconnected `startContent`.

## Explanation
`Selection::Clear` calls `SelectFrames(..., false)` for each styled range. `SelectFrames` is meant to return early for ranges that are no longer in the selection's document. That guard looks only at `mStart`. For a cross-shadow-boundary range, `GetMayCrossShadowBoundaryStartContainer()` can name a node that is no longer in a composed document. The guard misses this, so execution reaches the diagnostic assert at line 2006 and crashes.

## Patch summary
Extend the early-return guard in `SelectFrames` so that, for a cross-shadow-boundary range, it also returns `NS_OK` when the cross-shadow start container is missing or not in a composed document.

## Where the patch executes
The new check runs in `SelectFrames` right after the existing document guard. That is before the table-selection branch and before the assert at line 2006, and so before the disconnected start container is used. The state is already invalid when it runs, but the check only reads `IsInComposedDoc()` on the container, which is safe to call on a disconnected node. It therefore runs in time.

## Why a fix at the crash site would not work
Changing the assert alone would hide the failure without establishing the "range is live in this document" condition. The existing guard is the intended place for that condition. It is the one that tests the wrong boundary.

## Confidence
medium. I could not confirm from the source how the cross-shadow start becomes disconnected while `mStart` stays connected. The fix relies on the mismatch between the two boundaries that the code shows.

## Edit
FILE: dom/base/Selection.cpp
<<<<<<< SEARCH
    return NS_OK;  // Do nothing if the range is now in different document.
  }

  if (aRange.IsStaticRange() && !aRange.AsStaticRange()->IsValid()) {
=======
    return NS_OK;  // Do nothing if the range is now in different document.
  }

  if (aRange.MayCrossShadowBoundary()) {
    // The cross-shadow-boundary start container may have been disconnected
    // even though the range's regular start is still in the document.
    const nsINode* const crossShadowStart =
        aRange.GetMayCrossShadowBoundaryStartContainer();
    if (!crossShadowStart || !crossShadowStart->IsInComposedDoc()) {
      return NS_OK;
    }
  }

  if (aRange.IsStaticRange() && !aRange.AsStaticRange()->IsValid()) {
>>>>>>> REPLACE
