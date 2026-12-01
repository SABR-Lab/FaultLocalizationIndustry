## Anchoring frame
frame: #1
file:line: layout/painting/RetainedDisplayListBuilder.cpp:465
source line:                             aNewItem->GetPerFrameKey() &&

(The statement starting on line 464, `MOZ_DIAGNOSTIC_ASSERT(oldItem->GetPerFrameKey() == aNewItem->GetPerFrameKey() && ...)`, is the one that dereferences `oldItem`. Frame #0 `GetPerFrameKey` is a single-return accessor, so it cannot be the fault.)

## Violated condition
proposition: In `MergeState::ProcessItemFromNewList`, after `HasMatchingItemInOldList(aNewItem, &oldIndex)` returned true, `mOldItems[oldIndex.val].mItem` was null, so `oldItem` (line 463) was null. The match should only succeed for an old item that has not already been consumed (`!mOldItems[oldIndex.val].IsUsed()`), and that condition was false.
reported failure: "crash near null in [@ mozilla::MergeState::ProcessItemFromNewList]" in `GetPerFrameKey`, `nsDisplayList.h:2189`
what the report's values imply: A near-null address means `this` was null inside `GetPerFrameKey`. The receiver `oldItem` came from `mOldItems[...].mItem`, which was null.
what was invalid but not visible at the crash line: The old-list slot at `oldIndex` had already been consumed. `OldItemInfo::AddedToMergedList` (`RetainedDisplayListHelpers.h:158`) sets `mItem = nullptr`, and `Discard` does the same (`RetainedDisplayListBuilder.cpp:422`). The old display item itself is still alive and still listed in `frame->DisplayItems()`, with a stale `mOldList` and `mOldListIndex`. That is the case when it was reused as the merged item (`destItem == oldItem`) or added by `ProcessOldNode`. `HasMatchingItemInOldList` matches it again without checking the slot.

## Where it should have been established
file: layout/painting/RetainedDisplayListBuilder.cpp
function: MergeState::HasMatchingItemInOldList
line: 623
also touched: none
why it fails: `HasMatchingItemInOldList` returns true as soon as `GetOldListIndex` finds an item on the frame whose `mOldList` pointer equals the current old list. It never checks whether that slot is still available. A second new item for the same frame and per-frame-key (or a re-visit after the old item was merged via `ProcessOldNode` or an earlier match) therefore resolves to a slot whose `mItem` is null. `ProcessItemFromNewList` then dereferences it.

## Explanation
`MergeState` consumes `mOldItems` slots as old items are added to the merged list, and `AddedToMergedList` nulls `mItem`. The old display item stays registered in its frame's `DisplayItems()` with `mOldList` still pointing at the old list. When another new item for the same frame and key comes through `ProcessItemFromNewList`, `HasMatchingItemInOldList` finds that stale item and returns its index. `ProcessItemFromNewList` reads `mOldItems[oldIndex.val].mItem`, which is null, and calls `GetPerFrameKey()` on it. The crash is in the nested merge reached through `MergeChildLists`.

## Patch summary
`HasMatchingItemInOldList` now accepts a candidate old item only if its `mOldItems` slot has not already been used. Otherwise the new item is treated as unmatched and added as a new node.

## Where the patch executes
It runs inside `HasMatchingItemInOldList`, which is called at line 461 before `oldItem` is read at line 463. The slot becomes unavailable earlier, when `AddedToMergedList` or `Discard` runs. The guard therefore executes after the slot is consumed and before the null pointer is read.

## Why a fix at the crash site would not work
Null-checking `oldItem` at line 465 would only hide the bad match, and the later `mOldItems[oldIndex.val]` uses would still see a consumed slot. The place that decides whether an old item may be matched is `HasMatchingItemInOldList`. That is where the "slot not yet used" condition has to be enforced.

## Confidence
medium. I could not run anything or confirm the exact duplicate-key or revisit scenario in the fuzzer testcase. The fix relies on the verified fact that `AddedToMergedList` nulls `mItem` while the item stays in the frame's `DisplayItems()` with a matching `mOldList`. The existing `MOZ_DIAGNOSTIC_ASSERT(!IsUsed())` at line 468 already assumes a matched slot is unused.

## Edit
FILE: layout/painting/RetainedDisplayListBuilder.cpp
<<<<<<< SEARCH
        if (i->GetOldListIndex(mOldList, outerKey, aOutIndex)) {
          return true;
        }
=======
        // Skip old items whose slot has already been consumed (merged or
        // discarded); their mItem has been cleared.
        if (i->GetOldListIndex(mOldList, outerKey, aOutIndex) &&
            !mOldItems[aOutIndex->val].IsUsed()) {
          return true;
        }
>>>>>>> REPLACE
