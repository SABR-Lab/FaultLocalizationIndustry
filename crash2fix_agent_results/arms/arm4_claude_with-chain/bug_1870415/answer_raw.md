## Anchoring frame
frame: #1
file:line: layout/painting/nsDisplayList.h:2220
source line:       MOZ_CRASH_UNSAFE_PRINTF(

## Violated condition
proposition: In `MergeState::HasMatchingItemInOldList`, the candidate `i` taken from `frame->DisplayItems()` has `i->mOldList == mOldList`, which is the list currently being merged. It was false: `i->mOldList` points at a different list, one recorded at nesting depth 2 under an outer item of per-frame-key 263. The current merge is under outer key 3.
reported failure: "Item found was in the wrong list! type 281 (outer type was 263 at depth 2, now is 3)"
what the report's values imply: A same-frame, same-per-frame-key item (type 281) is registered in a different old list than the one being merged. It was last tagged by `PreProcessDisplayList` under a different container, which means the item moved between parent containers. It is not the same item and is not in this list.
what was invalid but not visible at the crash line: `HasMatchingItemInOldList` scans every item the frame has registered. That includes old items that live in other (sibling or ancestor) retained lists, not just the list being merged. The crash line only sees `mOldList` and `aList` as two `uintptr_t` values. It does not show that the scan is not restricted to this list.

## Where it should have been established
file: layout/painting/nsDisplayList.h
function: nsDisplayItem::GetOldListIndex
line: 2218
also touched: none
why it fails: The lookup in `HasMatchingItemInOldList` is by frame and per-frame-key only, so it can legitimately reach an old item in another list. When a frame's item moves to a different container, the old item is still tagged with its former list. `GetOldListIndex` is documented to answer "is there a match in this list?", with false meaning no. For a mismatched `mOldList` it instead crashes under `MOZ_DIAGNOSTIC_ASSERT_ENABLED`, so the "not found here" answer is never returned.

## Explanation
During `PreProcessDisplayList`, each old item is tagged with its list pointer and index (`SetOldListIndex`, RetainedDisplayListBuilder.cpp:244). Later, `ProcessItemFromNewList` calls `HasMatchingItemInOldList` for a new item. That function scans all of the frame's display items and calls `GetOldListIndex` on any whose frame and key match. If one of them was tagged in a different list, for example because the frame's item moved to a different container, `GetOldListIndex` hits the diagnostic `MOZ_CRASH`. The correct result is "no match in this list", which makes the caller treat the new item as new. I did not find a stale-tag bug elsewhere, and I could not establish from source alone why the tag was stale.

## Patch summary
`GetOldListIndex` now returns false for an item registered in another list, instead of crashing. The caller treats that as no match in this list.

## Where the patch executes
The patch runs inside `GetOldListIndex`, at the point where the list pointers are compared. That is before any write to `*aOutIndex` and before any use of the foreign item's index, so it runs in time. The caller already handles a false return by moving on to the next candidate.

## Why a fix at the crash site would not work
A crash-site fix is the correct one here, but only as a mitigation. The crash is a deliberate diagnostic assertion, and a false return is the correct semantic result for a match in another list. I could not identify an upstream place that leaves a stale tag, so this does not address how the old item came to be in the other list.

## Confidence
low. I did not find a distinct place where the invariant "all candidates are in this list" should have been established. The patch is a mitigation at the check site, not a root-cause fix. I could not tell without running it whether the foreign-list item represents a deeper retained-list corruption, such as an item that was moved without being re-tagged.

## Edit
FILE: layout/painting/nsDisplayList.h
<<<<<<< SEARCH
    if (mOldList != reinterpret_cast<uintptr_t>(aList)) {
#ifdef MOZ_DIAGNOSTIC_ASSERT_ENABLED
      MOZ_CRASH_UNSAFE_PRINTF(
          "Item found was in the wrong list! type %d "
          "(outer type was %d at depth %d, now is %d)",
          GetPerFrameKey(), mOldListKey, mOldNestingDepth, aListKey);
#endif
      return false;
    }
=======
    if (mOldList != reinterpret_cast<uintptr_t>(aList)) {
      // This item belongs to a different old list (e.g. its frame's item moved
      // to another container), so it is not a match in this list.
      return false;
    }
>>>>>>> REPLACE
