Ready to answer.

## Anchoring frame
frame: #1
file:line: dom/base/Selection.cpp:2006
source line:   MOZ_DIAGNOSTIC_ASSERT(startContent->IsInComposedDoc());

## Violated condition
proposition: In Selection::SelectFrames, startContent (the cross-shadow-boundary start container of aRange) was not in the composed document, although the earlier guard `aRange.GetComposedDocOfContainers() != document` had passed.
reported failure: Assertion failure: startContent->IsInComposedDoc()
what the report's values imply: none given
what was invalid but not visible at the crash line: The guard at line 1960 checks mStart, the regular start boundary, through GetComposedDocOfContainers(). The assertion checks the node returned by GetMayCrossShadowBoundaryStartContainer(). For a cross-shadow-boundary range these can be different nodes, so the guard does not establish the condition the assertion needs.

## Where it should have been established
file: dom/base/Selection.cpp
function: Selection::SelectFrames
line: 1959
also touched: none
why it fails: The "range is no longer in this document" early return examines only the regular start container. When the cross-shadow-boundary start container has been disconnected, the regular start can still be in the document. The guard passes and the code proceeds to the assertion with a start node that is not in the composed doc. This is reached from Selection::Clear, which is called by removeAllRanges.

## Explanation
Selection::Clear calls SelectFrames(…, false) for each styled range. SelectFrames skips ranges that have left the document, but it tests the wrong boundary for ranges that cross a shadow boundary. A range whose cross-shadow start container is disconnected passes the check. The code then reads that container as startContent and hits the diagnostic assertion at line 2006. Making the early return also cover the cross-shadow start container establishes the condition before the assertion.

## Patch summary
The early "different document" return in SelectFrames now also returns when the cross-shadow-boundary start container is not in the composed document.

## Where the patch executes
It runs at the top of SelectFrames, before the table-selection branch and before the startContent assertion. The condition is already false when the function is entered, and the check runs before the assertion reads it, so it runs in time.

## Why a fix at the crash site would not work
Deleting or weakening the assertion would only hide the inconsistent state. The existing guard is the code that is meant to filter out ranges outside the document, so the fix belongs there.

## Confidence
medium. I could not determine how the cross-shadow start container becomes disconnected while mStart stays in the document. I did not read the range mutation-update code.

## Edit
FILE: dom/base/Selection.cpp
<<<<<<< SEARCH
  if (MOZ_UNLIKELY(!document ||
                   aRange.GetComposedDocOfContainers() != document)) {
    return NS_OK;  // Do nothing if the range is now in different document.
  }
=======
  if (MOZ_UNLIKELY(!document ||
                   aRange.GetComposedDocOfContainers() != document)) {
    return NS_OK;  // Do nothing if the range is now in different document.
  }

  if (aRange.MayCrossShadowBoundary()) {
    const nsINode* const crossBoundaryStart =
        aRange.GetMayCrossShadowBoundaryStartContainer();
    if (crossBoundaryStart && !crossBoundaryStart->IsInComposedDoc()) {
      return NS_OK;  // The start of the cross-boundary range is disconnected.
    }
  }
>>>>>>> REPLACE
