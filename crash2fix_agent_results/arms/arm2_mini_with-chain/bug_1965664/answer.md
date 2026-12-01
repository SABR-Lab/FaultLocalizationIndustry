## Anchoring frame
frame: #3
file:line: dom/base/ContentIterator.cpp:1256
source line: ShadowRoot* root = ShadowDOMSelectionHelpers::GetShadowRoot(

## Violated condition
proposition: In mozilla::ContentSubtreeIterator::Next(), when mInclusiveAncestorsOfEndContainer[i].mIsDescendantInShadowTree is true, the local variable `root` (from ShadowDOMSelectionHelpers::GetShadowRoot(nextNode, mAllowCrossShadowBoundary)) is non-null at the point it is dereferenced by `root->GetFirstChild()`.
reported failure: not stated (signature indicates a near-null crash in nsINode::GetFirstChild reached from ContentSubtreeIterator::Next)
what the report's values imply: none given
what was invalid but not visible at the crash line: `root` was null (or otherwise invalid) even though the control flow assumed a usable ShadowRoot for `nextNode`.

## Where it should have been established
file: dom/base/ContentIterator.cpp
function: void ContentSubtreeIterator::Next()
line: 1255-1259
why it fails: The iterator caches `mIsDescendantInShadowTree` based on whether the traversed `child` was a ShadowRoot, but `ShadowDOMSelectionHelpers::GetShadowRoot()` only returns `aNode->GetShadowRootForSelection()` (RangeUtils.cpp:382-385). For some hosts, `GetShadowRootForSelection()` can return null (e.g. shadow roots that are not selectable/exposed for selection), so the cached flag and the later assumption in `Next()` can disagree.

## Explanation
During selection frame updates, Selection::SelectFrames drives ContentSubtreeIterator forward. In ContentSubtreeIterator::Next(), when it reaches an ancestor of the range end container marked as requiring a dive into its shadow tree, it asks ShadowDOMSelectionHelpers::GetShadowRoot(nextNode, ...) for that ancestor's ShadowRoot. If that helper returns null but the code still takes the mIsDescendantInShadowTree branch, it dereferences `root` (via `root->GetFirstChild()`), leading to a near-null crash.

## Patch summary
Add a defensive null-check before dereferencing `root` in the mIsDescendantInShadowTree branch, and stop the iteration if the expected ShadowRoot is unavailable.

## Where the patch executes
The new NS_WARN_IF(!root) check runs in ContentSubtreeIterator::Next() immediately before the dereference of `root->GetFirstChild()`, i.e. before the condition causes a crash, so it runs in time.

## Why a fix at the crash site would not work
The observed crash happens at/after the dereference; fixing only `nsINode::GetFirstChild()` or nsCOMPtr operators would not restore the iterator's intended invariants and would still leave `Next()` attempting to traverse into a non-existent ShadowRoot.

## Plan history
Hypothesis did not change.
