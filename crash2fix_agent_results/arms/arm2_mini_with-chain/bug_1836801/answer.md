## Anchoring frame
frame: #1
file:line: layout/painting/RetainedDisplayListBuilder.cpp:465
source line: aNewItem->GetPerFrameKey() &&

## Violated condition
proposition: In MergeState::ProcessItemFromNewList, aNewItem->Frame() is non-null at the point where ProcessItemFromNewList evaluates aNewItem->GetPerFrameKey() (and later uses aNewItem->Frame() for matching/iteration).
reported failure: not stated (crash signature only: crash near null in [@ mozilla::MergeState::ProcessItemFromNewList], GetPerFrameKey | mozilla::MergeState::ProcessItemFromNewList)
what the report's values imply: none given
what was invalid but not visible at the crash line: aNewItem's mFrame was null (or otherwise invalid), which is not mentioned on the assert line itself.

## Where it should have been established
file: layout/painting/RetainedDisplayListBuilder.cpp
function: RetainedDisplayListBuilder::MergeDisplayLists
line: 823
why it fails: MergeDisplayLists iterates the new list (aNewList->TakeItems()) and unconditionally passes each item into MergeState::ProcessItemFromNewList. If the new list contains an item with a cleared/deleted primary frame (item->Frame() == nullptr), the merge logic will still try to hash/match it by (GetPerFrameKey(), Frame()), triggering a near-null crash.

## Explanation
Retained display list merging assumes every incoming nsDisplayItem has a live primary frame because matching uses the (GetPerFrameKey(), Frame()) pair. When a frame has been cleared/deleted but an item referencing it still ends up in the new list, MergeDisplayLists forwards it into MergeState::ProcessItemFromNewList. The diagnostic assert at line 465 evaluates aNewItem->GetPerFrameKey() (and also uses aNewItem->Frame() on the same code path), which crashes when the item's frame pointer is null.

## Patch summary
Add a defensive filter in RetainedDisplayListBuilder::MergeDisplayLists to destroy and drop any new-list items with item->Frame() == nullptr before calling into MergeState::ProcessItemFromNewList.

## Where the patch executes
The new guard runs inside RetainedDisplayListBuilder::MergeDisplayLists, before calling merge.ProcessItemFromNewList(item, previousItemIndex). That is earlier than the point where the violated condition is relied on (inside ProcessItemFromNewList), so it runs in time to prevent the null dereference.

## Why a fix at the crash site would not work
The crash occurs while evaluating the (debug) assertion expression that already dereferences the invalid state; adding further checks inside ProcessItemFromNewList would still risk touching the null frame in existing logic. Filtering the item before entering merge logic avoids that.

## Plan history
Initial hypothesis (null Frame() on aNewItem reaching ProcessItemFromNewList) did not change.
