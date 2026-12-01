## Anchoring frame
frame: #0
file:line: layout/painting/nsDisplayList.h:2145-2148 (GetPerFrameKey definition; crash report line number 2189 appears to point at nearby code, not the GetPerFrameKey body)
source line: return (static_cast<uint32_t>(mExtraPageForPageNum)
            << (TYPE_BITS + (sizeof(mPerFrameIndex) * 8))) |
           (static_cast<uint32_t>(mPerFrameIndex) << TYPE_BITS) |
           static_cast<uint32_t>(mType);

## Violated condition
proposition: in MergeState::HasMatchingItemInOldList, the nsIFrame* `frame` obtained from `aItem->Frame()` is non-null at the point it is dereferenced as `frame->DisplayItems()`.
reported failure: not stated (crash signature: "crash near null")
what the report's values imply: none given
what was invalid but not visible at the crash line: the `this` pointer passed to GetPerFrameKey (or the `aItem`/`oldItem` used to reach it) was likely invalid because merge logic is operating on an nsDisplayItem whose associated frame is null/invalid.

## Where it should have been established
file: layout/painting/RetainedDisplayListBuilder.cpp
function: bool HasMatchingItemInOldList(nsDisplayItem* aItem, OldListIndex* aOutIndex)
line: 619-620
why it fails: the function unconditionally does `nsIFrame* frame = aItem->Frame(); for (nsDisplayItem* i : frame->DisplayItems())`, but some display items can reach merge with a null frame, so the dereference happens without checking.

## Explanation
During retained display list merging, ProcessItemFromNewList calls HasMatchingItemInOldList to look up an equivalent old item by iterating the current frame's per-frame display item list. That iteration assumes `aItem->Frame()` is always valid. If `aItem` has no frame (or its frame pointer has been cleared), the code dereferences `frame` and subsequently may also call GetPerFrameKey on unexpected objects, producing a near-null crash.

## Patch summary
Add a null check for `aItem->Frame()` in HasMatchingItemInOldList and treat it as "no match" when missing.

## Where the patch executes
The new guard runs immediately after `nsIFrame* frame = aItem->Frame()` and before the first dereference (`frame->DisplayItems()`), i.e. before the condition becomes false, so it executes in time to prevent the crash.

## Why a fix at the crash site would not work
The crash signature points at GetPerFrameKey, but the underlying invalid assumption is earlier: merge code should not dereference a null frame when trying to find matching old items. Guarding only inside GetPerFrameKey would not address other dereferences (like `frame->DisplayItems()`) and would still leave merge operating on invalid items.

## Plan history
Initial hypothesis (null/invalid frame reaching merge) remained unchanged.
