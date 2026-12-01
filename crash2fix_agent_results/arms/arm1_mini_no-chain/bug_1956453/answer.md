## Anchoring frame
frame: #0
file:line: layout/painting/nsDisplayList.h:2156
source line: return (static_cast<uint32_t>(mExtraPageForPageNum)

## Violated condition
proposition: in mozilla::MergeState::ProcessItemFromNewList, the nsDisplayItem* oldItem read from mOldItems[oldIndex.val].mItem is a valid, live nsDisplayItem object when oldItem->GetPerFrameKey() is executed
reported failure: EXCEPTION_ACCESS_VIOLATION_READ
what the report's values imply: none given
what was invalid but not visible at the crash line: the `this` pointer (nsDisplayItem instance) passed to GetPerFrameKey() was invalid/stale, so reading member fields faulted

## Where it should have been established
file: layout/painting/RetainedDisplayListBuilder.cpp
function: MergeState::HasMatchingItemInOldList
line: 625
why it fails: HasMatchingItemInOldList walks `frame->DisplayItems()` and uses items for matching without filtering out items whose frames were deleted (HasDeletedFrame()). Such stale items are not safe to call Frame()/GetPerFrameKey() on, and can lead to selecting an oldIndex pointing at an invalid item that later crashes when accessed.

## Explanation
MergeState attempts to match each new display item against an old retained item by scanning the frame's DisplayItems() and comparing per-frame keys. If that list contains stale items (e.g. items that had RemoveFrame() called and are flagged DeletedFrame), matching can incorrectly consider them and return an old index for an item that is no longer safe to dereference. Later, ProcessItemFromNewList dereferences the matched old item to compare keys, and GetPerFrameKey reads from invalid memory, producing the access violation.

## Patch summary
Skip matching if the new item already has HasDeletedFrame(), and skip any candidate items in frame->DisplayItems() that have HasDeletedFrame(). Also cache the new item's per-frame key to avoid repeatedly reading it.

## Where the patch executes
The added guards execute inside MergeState::HasMatchingItemInOldList, before any matching candidate is accepted and before ProcessItemFromNewList later calls oldItem->GetPerFrameKey(); this runs early enough to prevent selecting/using stale items.

## Why a fix at the crash site would not work
The crash occurs while reading members from an invalid nsDisplayItem; adding checks inside GetPerFrameKey() cannot safely inspect state without already dereferencing the invalid object. The fix must prevent stale items from being selected/used earlier in the merge.

## Plan history
Hypothesis did not change.
