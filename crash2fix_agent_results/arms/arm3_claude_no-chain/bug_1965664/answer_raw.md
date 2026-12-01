## Anchoring frame
frame: #3
file:line: dom/base/ContentIterator.cpp:1258 (the report says 1256; this checkout has shifted by a couple of lines)
source line: `      nextNode = root->GetFirstChild();`

## Violated condition
proposition: In `ContentSubtreeIterator::Next()`, an entry `mInclusiveAncestorsOfEndContainer[i]` has `mIsDescendantInShadowTree == true`, so the code dives into `root = GetShadowRoot(nextNode, mAllowCrossShadowBoundary)`. That `root` was null at this point, because `nextNode->GetShadowRootForSelection()` returned nullptr.
reported failure: crash near null at `ContentSubtreeIterator::Next`, reached through `nsINode::GetFirstChild`.
what the report's values imply: The null dereference happens inside `GetFirstChild`, so the receiver is null. That fits `root` being null.
what was invalid but not visible at the crash line: `CacheInclusiveAncestorsOfEndContainer` set `mIsDescendantInShadowTree` from `child->IsShadowRoot()` alone. It never checked that the host (`parent`) is a valid selection shadow host. `GetShadowRootForSelection()` returns null for hosts with a UA-widget shadow root (`<details>`, `<video>`) and for `<use>`. The cached flag therefore disagrees with the lookup `Next()` makes later.

## Where it should have been established
file: dom/base/ContentIterator.cpp
function: ContentSubtreeIterator::CacheInclusiveAncestorsOfEndContainer
line: 1029
also touched: none
why it fails: The loop climbs with `GetParentNodeInSameSelection`, which uses `GetParentOrShadowHostNode()`. That call crosses from a ShadowRoot to its host without checking `GetShadowRootForSelection()`. The cache records `isDescendantInShadowTree = true` for hosts that `Next()` later treats as having no shadow root.

## Explanation
The end container sits inside a UA-widget shadow tree, or a `<use>` host's tree. The cache walks up through the ShadowRoot to its host and flags that entry as "descendant in shadow tree". During `SelectFrames`, `Next()` reaches the host and calls `GetShadowRoot()`, which goes through `GetShadowRootForSelection()` and returns null for this host type. The flagged branch then runs `root->GetFirstChild()` on that null pointer and crashes.

## Patch summary
In the ancestor cache, stop climbing when the parent reached from a ShadowRoot is not a valid selection shadow host. No entry can then carry the shadow-tree flag without a non-null selection shadow root.

## Where the patch executes
It runs in `CacheInclusiveAncestorsOfEndContainer`, called from `Init`. That is before any `Next()` call, so before the flagged entry could be consumed. The check uses the same `GetShadowRootForSelection()` predicate that `Next()` uses, and it reads the host node, which is still valid at that point.

## Why a fix at the crash site would not work
A null check in `Next()` would hide the inconsistent cache but would not repair it. The other consumers of the ancestor list would still see an entry that claims a shadow tree the lookup says doesn't exist.

## Confidence
medium. I did not confirm which of the two `GetFirstChild` calls (line 1258 or 1274) the crash line maps to. The `root->GetFirstChild()` reading is the one that fits a null receiver. I also did not construct a reproducer.

## Edit
FILE: dom/base/ContentIterator.cpp
<<<<<<< SEARCH
    const bool isDescendantInShadowTree =
        IterAllowCrossShadowBoundary() && child->IsShadowRoot();

    info.mAncestor = parent->AsContent();
=======
    const bool isDescendantInShadowTree =
        IterAllowCrossShadowBoundary() && child->IsShadowRoot();
    if (isDescendantInShadowTree && !parent->GetShadowRootForSelection()) {
      // The host is not a valid shadow host for selection (e.g. UA widget or
      // <use>), so Next() could not dive into its shadow root.
      break;
    }

    info.mAncestor = parent->AsContent();
>>>>>>> REPLACE
