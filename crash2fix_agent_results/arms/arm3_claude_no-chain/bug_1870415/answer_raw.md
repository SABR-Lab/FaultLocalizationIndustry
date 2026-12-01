Status: I've traced the old-item bookkeeping. `mOldList` is only ever set per list during pre-processing and is never cleared, so an item in a different old list can legitimately share a frame and per-frame key with a new item. I'm writing the fix now.

## Anchoring frame
frame: #1
file:line: layout/painting/nsDisplayList.h:2220
source line:       MOZ_CRASH_UNSAFE_PRINTF(

## Violated condition
proposition: In `MergeState::HasMatchingItemInOldList`, every candidate `i` taken from `frame->DisplayItems()` with `i->Frame() == frame` and the same per-frame key as `aItem` was assumed to be in `MergeState::mOldList`, the list currently being merged. That assumption is false: `i->mOldList != mOldList`, because `i` sits in a different old list under another outer item.
reported failure: "Item found was in the wrong list! type 281 (outer type was 263 at depth 2, now is 3)"
what the report's values imply: Per-frame key 281 is the candidate's key. It was registered by `PreProcessDisplayList` in a list nested at depth 2 under an outer item with key 263. The current merge is under an outer item with key 3. So the same frame and key has an old item in one list and a new item in another list. That happens when the item's parent container changed.
what was invalid but not visible at the crash line: The receiver is an item of the same frame and key that belongs to a different old list. `mOldList` is only overwritten by `PreProcessDisplayList` and is never cleared, so it can also be stale. `HasMatchingItemInOldList` never checks list membership before calling `GetOldListIndex`.

## Where it should have been established
file: layout/painting/RetainedDisplayListBuilder.cpp
function: mozilla::MergeState::HasMatchingItemInOldList
line: 632
also touched: layout/painting/nsDisplayList.h
why it fails: The loop filters candidates only by frame and per-frame key. It never filters by which old list the candidate belongs to. `GetOldListIndex` then treats a candidate in another list as a fatal error instead of "no match in this list". The new item has an unmodified frame, so it is not forced down the rebuild path.

## Explanation
A frame's old item can sit in one old list, for example under a different wrapper item. A new item for the same frame and key is then built under a different parent. When merging the new parent's children, `ProcessItemFromNewList` calls `HasMatchingItemInOldList`. That walks all of the frame's display items and finds the old item from the other list. `GetOldListIndex` sees `mOldList != aList` and crashes under diagnostic asserts. In release builds the same condition simply returns false, so "no match in this list" is the intended behaviour.

## Patch summary
Add a const `IsInOldList(aList)` accessor on `nsDisplayItem`. `HasMatchingItemInOldList` now skips candidates that belong to a different old list before calling `GetOldListIndex`.

## Where the patch executes
It runs inside the candidate loop of `HasMatchingItemInOldList`. That is before `GetOldListIndex` is called, so it runs before the mismatch is treated as fatal. It only reads `mOldList` as a pointer comparison and dereferences nothing.

## Why a fix at the crash site would not work
Relaxing the check inside `GetOldListIndex` would only remove the diagnostic and would not fix why the lookup considers other lists' items. The caller is where candidates should be restricted to the list being merged.

## Confidence
medium. I could not determine from the source alone which restructuring produces the cross-list item. The fix matches the release-build behaviour, where `GetOldListIndex` returns false.

## Edit
FILE: layout/painting/nsDisplayList.h
<<<<<<< SEARCH
  bool GetOldListIndex(nsDisplayList* aList, uint32_t aListKey,
                       OldListIndex* aOutIndex) {
=======
  bool IsInOldList(nsDisplayList* aList) const {
    return mOldList == reinterpret_cast<uintptr_t>(aList);
  }

  bool GetOldListIndex(nsDisplayList* aList, uint32_t aListKey,
                       OldListIndex* aOutIndex) {
>>>>>>> REPLACE

FILE: layout/painting/RetainedDisplayListBuilder.cpp
<<<<<<< SEARCH
      if (i != aItem && i->Frame() == frame &&
          i->GetPerFrameKey() == aItem->GetPerFrameKey()) {
=======
      if (i != aItem && i->Frame() == frame &&
          i->GetPerFrameKey() == aItem->GetPerFrameKey() &&
          i->IsInOldList(mOldList)) {
>>>>>>> REPLACE
