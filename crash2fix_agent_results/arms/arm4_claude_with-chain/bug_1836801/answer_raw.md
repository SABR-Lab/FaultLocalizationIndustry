## Anchoring frame
frame: #1
file:line: layout/painting/RetainedDisplayListBuilder.cpp:465
source line:                                 aNewItem->GetPerFrameKey() &&

## Violated condition
proposition: In `MergeState::ProcessItemFromNewList`, `oldIndex` (set by `HasMatchingItemInOldList` from the matching item's `mOldListIndex`) names a live entry of `mOldItems`. That is, `mOldItems[oldIndex.val].mItem` is non-null and equals the matched frame display item `i`. Instead, `oldItem` at line 463 was null, so `oldItem->GetPerFrameKey()` crashed near null.
reported failure: "crash near null in [@ mozilla::MergeState::ProcessItemFromNewList]"
what the report's values imply: the dereferenced `oldItem` is null or near null. The `mItem` field was cleared by `OldItemInfo::Discard`, or by the `mOldItems[i].mItem = nullptr` at line 224. The entry at that index is no longer the item that the matched item's stored index claims.
what was invalid but not visible at the crash line: the index stored on the matched item (`mOldList` and `mOldListIndex`, set by `SetOldListIndex`) is only validated by comparing the list address in `GetOldListIndex`. It is never checked against the `mOldItems` entry it points to. The item can carry a stale index from an earlier paint, or the entry can have been nulled. The frame's `DisplayItems()` still contains such an item.

## Where it should have been established
file: layout/painting/RetainedDisplayListBuilder.cpp
function: MergeState::HasMatchingItemInOldList
line: 623
also touched: none
why it fails: `HasMatchingItemInOldList` accepts any frame display item whose per-frame key matches and whose `mOldList` pointer equals this list's address. It then returns that item's stored index without checking that `mOldItems[index].mItem == i`. When the entry is null (discarded or removed) or belongs to another item, the lookup still returns true. `ProcessItemFromNewList` then dereferences the null `mItem`. I did not confirm which path leaves the stale index. I checked `nsDisplayItem::~nsDisplayItem` and `RemoveDisplayItemDataForDeletion`, and both remove destroyed items from the frame's list.

## Explanation
`MarkFramesForDisplayList`/`MarkAndSweep` (lines 193-244) record each old item's index in `mOldItems` through `SetOldListIndex`. Entries are later nulled by line 224 or by `Discard`. `HasMatchingItemInOldList` trusts the index recorded on a frame display item and only compares the list address. If the matched item's recorded index points at an entry that no longer holds that item, the function still returns true. `ProcessItemFromNewList` then reads `mOldItems[oldIndex.val].mItem`, gets null, and crashes in `GetPerFrameKey`.

## Patch summary
`HasMatchingItemInOldList` now accepts a candidate only if its recorded index is in range and `mOldItems[index].mItem` is that same item. A stale or nulled entry is treated as "no match", so the new item is added as a fresh node.

## Where the patch executes
It runs inside `HasMatchingItemInOldList`, before `ProcessItemFromNewList` reads `mOldItems[oldIndex.val].mItem` at line 463. That is before the null value is used, so it runs in time.

## Why a fix at the crash site would not work
A null check on `oldItem` at line 463 would only hide the symptom. A stale index could also point at a different live item, and no check on `oldItem` alone catches that. Validating the index where it is looked up fixes both cases. This is a medium-confidence view. The lookup is where the invalid index enters, and the crash line is only where it is used.

## Confidence
medium. I could not read the exact crashing revision (the line numbers in the report don't match this checkout). I also could not determine what leaves the stale or nulled index on the item. The patch makes the lookup robust to either case but does not remove the underlying cause.

## Edit
FILE: layout/painting/RetainedDisplayListBuilder.cpp
<<<<<<< SEARCH
        if (i->GetOldListIndex(mOldList, outerKey, aOutIndex)) {
          return true;
        }
=======
        if (i->GetOldListIndex(mOldList, outerKey, aOutIndex) &&
            aOutIndex->val < mOldItems.Length() &&
            mOldItems[aOutIndex->val].mItem == i) {
          return true;
        }
>>>>>>> REPLACE
