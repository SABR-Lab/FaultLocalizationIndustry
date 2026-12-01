## Anchoring frame
frame: #0
file:line: layout/painting/RetainedDisplayListBuilder.cpp:464
source line:       MOZ_DIAGNOSTIC_ASSERT(oldItem->GetPerFrameKey() ==

## Violated condition
proposition: In `MergeState::ProcessItemFromNewList`, `oldItem` (`mOldItems[oldIndex.val].mItem`) is a live display item. It was null at that point. The entry at `oldIndex` had already been consumed, because `OldItemInfo::AddedToMergedList` sets `mItem = nullptr`. `GetPerFrameKey()` was therefore called on a null receiver.
reported failure: EXCEPTION_ACCESS_VIOLATION_READ
what the report's values imply: A read fault inside `GetPerFrameKey()` at `nsDisplayList.h:2156`. That fits a null or invalid `this` for the old item. No addresses are given.
what was invalid but not visible at the crash line: The receiver `oldItem`. It comes from `mOldItems[oldIndex.val].mItem`, and `oldIndex` was returned by `HasMatchingItemInOldList`. That function never checks whether the matched old entry is still unused. A reused or merged old item stays in `frame->DisplayItems()` and keeps its `mOldList` and `mOldListIndex`, so `GetOldListIndex` still returns it. The entry's `mItem` has already been nulled.

## Where it should have been established
file: layout/painting/RetainedDisplayListBuilder.cpp
function: MergeState::HasMatchingItemInOldList
line: 633
also touched: none
why it fails: The function matches on frame, per-frame key and old-list identity only. It does not check that the entry at the returned index is still unused. If an earlier item in the merge has already consumed that old entry, `AddedToMergedList` has set `mItem` to null and `mUsed` to true. A later new item with the same frame and key, in the same nested list, still matches it. The caller then dereferences the null `mItem`.

## Explanation
During a merge, each old entry that is reused or matched is marked used and its `mItem` is cleared. The old item itself stays alive in the merged list. It stays registered in `frame->DisplayItems()` and keeps its old-list marker. A later new item with the same frame and per-frame key finds that item through `HasMatchingItemInOldList`, which returns the consumed index. `ProcessItemFromNewList` then reads `mOldItems[idx].mItem`, gets null, and faults in `oldItem->GetPerFrameKey()`. The guard has to sit in the lookup, before the index is returned.

## Patch summary
`HasMatchingItemInOldList` now accepts a candidate only if its old-list entry is still unused. A consumed entry makes the new item fall through to the ordinary "new item" path.

## Where the patch executes
It runs inside `HasMatchingItemInOldList`, which `ProcessItemFromNewList` calls before it reads `mOldItems[oldIndex.val].mItem`. That is before the null pointer is read. The check reads `mUsed`, which stays valid, not the nulled item.

## Why a fix at the crash site would not work
A null check on `oldItem` at line 464 would only hide the symptom, and the `IsChanged()` and `IsUsed()` checks that follow rely on the same entry. The lookup is where a consumed entry is wrongly reported as a match.

## Confidence
medium. I derived this from the source only. I could not confirm which duplicate-key or stale-marker scenario produces the second match in the real crash. I did not find an upstream reference for this exact check.

## Edit
FILE: layout/painting/RetainedDisplayListBuilder.cpp
<<<<<<< SEARCH
        if (i->GetOldListIndex(mOldList, outerKey, aOutIndex)) {
          return true;
        }
=======
        if (i->GetOldListIndex(mOldList, outerKey, aOutIndex) &&
            !mOldItems[aOutIndex->val].IsUsed()) {
          return true;
        }
>>>>>>> REPLACE
