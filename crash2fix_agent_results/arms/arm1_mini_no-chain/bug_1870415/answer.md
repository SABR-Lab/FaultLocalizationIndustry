## Anchoring frame
frame: #1
file:line: layout/painting/nsDisplayList.h:2220
source line:       MOZ_CRASH_UNSAFE_PRINTF(

## Violated condition
proposition: in nsDisplayItem::GetOldListIndex, `mOldList` must equal `reinterpret_cast<uintptr_t>(aList)` at the point it is checked (i.e. the nsDisplayItem being queried must have been preprocessed with SetOldListIndex for the same `aList` that the caller is currently merging).
reported failure: "Item found was in the wrong list! type 281 (outer type was 263 at depth 2, now is 3)"
what the report's values imply: the item being queried has per-frame-key 281; when its old-list fields were set it recorded outer key 263 at nesting depth 2, but the caller is now querying it with aListKey 3 (a different outer item / nesting depth context), so the stored `mOldList` pointer does not match the `mOldList` pointer being queried.
what was invalid but not visible at the crash line: the `nsDisplayItem* i` selected by MergeState::HasMatchingItemInOldList came from `frame->DisplayItems()` but did not belong to `mOldList` (it still had old-list bookkeeping from a different retained display list instance).

## Where it should have been established
file: layout/painting/RetainedDisplayListBuilder.cpp
function: RetainedDisplayListBuilder::PreProcessDisplayList
line: 244
why it fails: PreProcessDisplayList only calls `item->SetOldListIndex(aList, ...)` for items it walks in the specific list being preprocessed. Later, MergeState::HasMatchingItemInOldList searches `frame->DisplayItems()` for an item with the same frame and per-frame-key, but `frame->DisplayItems()` can include items from other retained lists (different outer item / nesting depth), so a matching-key item may not have had SetOldListIndex called with the current `mOldList`.

## Explanation
During retained display list merging, MergeState::HasMatchingItemInOldList tries to find the “old” item corresponding to a “new” item by scanning `frame->DisplayItems()` for the same per-frame-key. In some cases that array contains an item from a different retained display list (different outer item / nesting depth) that happens to share the per-frame-key. When that wrong item is queried with `GetOldListIndex(mOldList, outerKey, ...)`, its stored `mOldList` doesn’t match the current `mOldList`, triggering the diagnostic MOZ_CRASH.

## Patch summary
Tighten the matching logic in MergeState::HasMatchingItemInOldList to only accept a candidate if `GetOldListIndex(mOldList, outerKey, ...)` succeeds; otherwise ignore it and keep searching.

## Where the patch executes
The patch runs inside MergeState::HasMatchingItemInOldList (RetainedDisplayListBuilder.cpp:626+) before the merge uses the returned index to look up `mOldItems[oldIndex]`. It executes while the condition is still true for correct candidates (items preprocessed for this `mOldList`) and prevents selecting an item whose `mOldList` differs.

## Why a fix at the crash site would not work
Changing nsDisplayItem::GetOldListIndex to silently accept mismatched `mOldList` would let MergeState index into the wrong old DAG/old-items array, corrupting the merge. The correct fix is to avoid choosing a cross-list candidate in the first place.

## Plan history
Initial hypothesis (cross-list item selected from frame->DisplayItems) was confirmed by the crash message’s differing outer key/depth values and by the code path in HasMatchingItemInOldList that scans frame->DisplayItems without ensuring candidates belong to mOldList.
