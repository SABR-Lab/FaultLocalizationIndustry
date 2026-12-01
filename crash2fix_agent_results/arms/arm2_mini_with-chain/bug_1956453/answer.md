## Anchoring frame
frame: #0 (caller +1 in chain; crash occurs evaluating assertion)
file:line: layout/painting/RetainedDisplayListBuilder.cpp:464
source line: MOZ_DIAGNOSTIC_ASSERT(oldItem->GetPerFrameKey() ==

## Violated condition
proposition: In MergeState::ProcessItemFromNewList (layout/painting/RetainedDisplayListBuilder.cpp:464), the pointer oldItem = mOldItems[oldIndex.val].mItem refers to a live nsDisplayItem object when oldItem->GetPerFrameKey() is evaluated.
reported failure: EXCEPTION_ACCESS_VIOLATION_READ
what the report's values imply: none given (no faulting address or register values were provided), but an AV read in nsDisplayItem::GetPerFrameKey strongly implies the nsDisplayItem receiver (oldItem) is invalid (use-after-free or poisoned pointer).
what was invalid but not visible at the crash line: the lifetime/validity of mOldItems[oldIndex.val].mItem; GetPerFrameKey itself only reads fields, so the crash comes from the object being invalid, not the arithmetic.

## Where it should have been established
file: layout/painting/RetainedDisplayListBuilder.cpp
function: MergeState::HasMatchingItemInOldList
line: 625
why it fails: HasMatchingItemInOldList scans frame->DisplayItems() and can match an item whose primary frame has already been deleted (i->HasDeletedFrame(), which implies i->Frame() would assert/ be unsafe). Such a stale item can still have the same per-frame key, allowing GetOldListIndex to return an index whose mOldItems entry points at freed memory; ProcessItemFromNewList then dereferences it.

## Explanation
During retained display list merging, ProcessItemFromNewList tries to find a corresponding old item to reuse by calling HasMatchingItemInOldList. That helper iterates the frame's remembered display items and compares per-frame keys without excluding items that have had their frame deleted. If a stale/deleted item is encountered and considered a match, the merge uses its old-list index and later dereferences the corresponding mOldItems pointer, crashing when GetPerFrameKey reads from freed memory.

## Patch summary
Skip display items with HasDeletedFrame() while searching for matching old items in HasMatchingItemInOldList, preventing stale pointers from being used to produce an oldIndex.

## Where the patch executes
The new check runs inside MergeState::HasMatchingItemInOldList, before returning an oldIndex and before ProcessItemFromNewList loads and dereferences oldItem; it therefore runs while the condition (only consider live items) can still be enforced.

## Why a fix at the crash site would not work
Guarding at the crash site would either still require dereferencing oldItem to validate it (which can crash) or would paper over an incorrect match; the correct fix is to prevent producing oldIndex from deleted/stale items in the first place.

## Plan history
Initial hypothesis was that HasMatchingItemInOldList could match stale display items from frame->DisplayItems(); after inspecting nsDisplayItem::RemoveFrame and the lack of filtering in HasMatchingItemInOldList, the hypothesis remained unchanged.
