## Anchoring frame
frame: #1
file:line: layout/painting/nsDisplayList.h:2218
source line:     if (mOldList != reinterpret_cast<uintptr_t>(aList)) {

## Violated condition
proposition: i->mOldList == reinterpret_cast<uintptr_t>(mOldList) (the MergeState::mOldList for the merge currently being performed) at the point MergeState::HasMatchingItemInOldList calls i->GetOldListIndex(mOldList, outerKey, aOutIndex)
reported failure: "Hit MOZ_CRASH(Item found was in the wrong list! type 281 (outer type was 263 at depth 2, now is 3))"
what the report's values imply: The candidate matching item had per-frame-key type 281, but its recorded outer list key was 263 at nesting depth 2, while the current lookup is happening with outer list key 3. That mismatch indicates the item being queried still has old-list metadata from a different retained display list / different container nesting.
what was invalid but not visible at the crash line: the nsDisplayItem instance found via frame->DisplayItems() (receiver of GetOldListIndex) had stale/incorrect mOldList (and related debug mOldListKey/mOldNestingDepth) for the current merge.

## Where it should have been established
file: layout/painting/RetainedDisplayListBuilder.cpp
function: MergeState::HasMatchingItemInOldList
line: 631-636
why it fails: HasMatchingItemInOldList searches frame->DisplayItems() for any other item with the same per-frame-key and then unconditionally calls GetOldListIndex expecting it to belong to the current old list. In practice, frame->DisplayItems() can contain items from other retained lists (e.g. from a different outer container / nesting depth), so the first key match may refer to an item whose mOldList points at a different nsDisplayList, triggering the diagnostic MOZ_CRASH.

## Explanation
During retained display list merging, MergeState::HasMatchingItemInOldList tries to find the old-list index for “the matching old item” by scanning frame->DisplayItems(). When it encounters an item with the same per-frame-key, it calls GetOldListIndex with the current merge's mOldList. If that item actually belongs to a different retained list (stale metadata from another nesting depth), GetOldListIndex detects that mOldList does not match the provided list pointer and crashes with the “wrong list” diagnostic.

## Patch summary
Treat GetOldListIndex() returning false as a non-match in HasMatchingItemInOldList, and continue searching, rather than letting the diagnostic crash fire for items that match by key but belong to a different list.

## Where the patch executes
The new guard executes in MergeState::HasMatchingItemInOldList before the crash point (it is the direct caller of nsDisplayItem::GetOldListIndex). It runs while state is still valid enough to decide “this candidate item is not from our old list” and avoids treating cross-list items as matches.

## Why a fix at the crash site would not work
a fix at the crash site would either have to remove/relax the list-consistency check (hiding a real invariant violation) or still require reading the same stale mOldList state; the correct behavior for merging is to ignore items that don’t belong to the current old list when searching for matches.

## Plan history
Hypothesis did not change.
