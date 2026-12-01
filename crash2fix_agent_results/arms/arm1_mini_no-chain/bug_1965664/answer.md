## Anchoring frame
frame: #3
file:line: dom/base/ContentIterator.cpp:1256
source line: ShadowRoot* root = ShadowDOMSelectionHelpers::GetShadowRoot(

## Violated condition
proposition: In mozilla::ContentSubtreeIterator::Next at dom/base/ContentIterator.cpp:1258, when mInclusiveAncestorsOfEndContainer[i].mIsDescendantInShadowTree is true, the local `root` returned by ShadowDOMSelectionHelpers::GetShadowRoot(nextNode, mAllowCrossShadowBoundary) is non-null before executing `root->GetFirstChild()`.
reported failure: not stated
what the report's values imply: none given (no explicit null/addr value; only "crash near null" and the stack showing nsINode::GetFirstChild reached from ContentSubtreeIterator::Next).
what was invalid but not visible at the crash line: `root` was null even though the iterator believed it should dive into a shadow root.

## Where it should have been established
file: dom/base/ContentIterator.cpp
function: ContentSubtreeIterator::CacheInclusiveAncestorsOfEndContainer
line: 1011
why it fails: CacheInclusiveAncestorsOfEndContainer derives AncestorInfo::mIsDescendantInShadowTree from `child->IsShadowRoot()` and stores it for later use, but the later code in Next() assumes that implies `GetShadowRoot(ancestor, ...)` will return a non-null, selectable/web-exposed ShadowRoot. That assumption can be false, so Next() can dereference a null ShadowRoot pointer.

## Explanation
Selection::SelectFrames iterates a range using ContentSubtreeIterator. ContentSubtreeIterator caches ancestors of the end container and marks where traversal should enter a shadow tree. During Next(), when it reaches such an ancestor it calls ShadowDOMSelectionHelpers::GetShadowRoot(nextNode, ...) and unconditionally dereferences it via root->GetFirstChild(). If GetShadowRootForSelection() returns null for that node (even though the cached flag indicates a shadow-root boundary), this becomes a near-null crash.

## Patch summary
Guard the `root->GetFirstChild()` dereference in ContentSubtreeIterator::Next() by checking `root` and terminating the iterator early if it is unexpectedly null.

## Where the patch executes
The new NS_WARN_IF(!root) check runs in ContentSubtreeIterator::Next() immediately after computing `root` and before dereferencing it; i.e. it runs at the exact point the condition first becomes false (root null) and therefore runs in time to prevent the crash.

## Why a fix at the crash site would not work
a fix at the crash site is correct because the crash is the dereference of `root` inside Next(); adding the guard at the dereference is the earliest point that can reliably observe root being null without itself crashing.

## Plan history
Hypothesis did not change.
