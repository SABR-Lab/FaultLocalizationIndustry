## Anchoring frame
frame: #3
file:line: dom/base/ContentIterator.cpp:1258 (the report attributes it to :1256, the `GetShadowRoot` call whose result is used on line 1258)
source line: `      nextNode = root->GetFirstChild();`

## Violated condition
proposition: In `ContentSubtreeIterator::Next`, whenever `mInclusiveAncestorsOfEndContainer[i].mIsDescendantInShadowTree` is true, `root` (`ShadowDOMSelectionHelpers::GetShadowRoot(nextNode, mAllowCrossShadowBoundary)`) is non-null. That did not hold, so `root->GetFirstChild()` read `mFirstChild` at a near-null address.
reported failure: "crash near null at [@ mozilla::ContentSubtreeIterator::Next]". The frames are `nsINode::GetFirstChild` and `nsCOMPtr::get`.
what the report's values imply: the crash address is near null, which means a null `ShadowRoot*` was dereferenced at the `mFirstChild` offset.
what was invalid but not visible at the crash line: the cached flag `mIsDescendantInShadowTree`. It was set by `CacheInclusiveAncestorsOfEndContainer()` using a looser test than the one `Next()` later uses to look up the shadow root.

## Where it should have been established
file: dom/base/ContentIterator.cpp
function: ContentSubtreeIterator::CacheInclusiveAncestorsOfEndContainer
line: 1029
also touched: none
why it fails: The cache sets the flag to `IterAllowCrossShadowBoundary() && child->IsShadowRoot()`. That is true for any shadow root, including UA-widget shadow roots (`<details>`, `<video>`, `<input>` internals) and hosts that can't attach shadow DOM (`<use>`). `Next()` finds the root through `nsINode::GetShadowRootForSelection()`, which returns null for those cases. The two tests disagree, so the flag is true while `root` is null.

## Explanation
The end container of the range is inside a UA-widget shadow tree. The cache walks up through `GetParentOrShadowHostNode()` and marks the host's entry with `mIsDescendantInShadowTree = true`. In `Next()`, the iterator reaches that host as `nextNode`. `GetShadowRoot()` filters out UA-widget and non-attachable hosts and returns null. The code takes the `mIsDescendantInShadowTree` branch and calls `root->GetFirstChild()` on null. `execCommand` bold reaches this through `Selection::SelectFrames`.

## Patch summary
The cache now sets `mIsDescendantInShadowTree` only when the parent's `GetShadowRootForSelection()` is the child shadow root. That is the same predicate `Next()` uses, so the flag and `root` can no longer disagree.

## Where the patch executes
It runs in `CacheInclusiveAncestorsOfEndContainer()`, during iterator initialization. That is before `Next()` ever reads the flag, and before the flag could become inconsistent with `root`, so it runs in time.

## Why a fix at the crash site would not work
A null check on `root` in `Next()` would hide the symptom, but the flag would still be wrong. A UA-widget host would then fall into the wrong branch, and the iterator would fail to descend correctly. Fixing the flag where it is computed keeps both sides consistent.

## Confidence
medium. I did not confirm which element type triggers it, and I did not check whether other code reads the flag. The mismatch between the cache's test and `GetShadowRootForSelection()` is clear from the source. When the flag is false, a UA-widget host takes the `else` branch with null `root` and descends into its light-DOM first child. I believe that is the intended behavior, but I did not verify it.

## Edit
FILE: dom/base/ContentIterator.cpp
<<<<<<< SEARCH
    const bool isDescendantInShadowTree =
        IterAllowCrossShadowBoundary() && child->IsShadowRoot();
=======
    // Only treat the child as being in a shadow tree of parent if parent's
    // shadow root is one that selection can cross into, matching what
    // ContentSubtreeIterator::Next() looks up with GetShadowRoot().
    const bool isDescendantInShadowTree =
        IterAllowCrossShadowBoundary() && child->IsShadowRoot() &&
        parent->GetShadowRootForSelection() == child;
>>>>>>> REPLACE
