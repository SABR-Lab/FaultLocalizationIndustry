Status: the cause is `ButtonControlFrame`. It is an `nsBlockFrame` subclass used for `<input type=button>` and `<input type=color>`, and it has no frame type of its own in `CreateContinuingFrame`. Unlike the combobox, it never resets an incomplete reflow status. I'm writing the final patch now.

## Anchoring frame
frame: #1
file:line: layout/base/nsCSSFrameConstructor.cpp:8041
source line:     MOZ_CRASH("unexpected frame type");

## Violated condition
proposition: In `nsBlockFrame::ReflowBlockFrame`, the child `frame` reported `!frameReflowStatus.IsFullyComplete()`, so `CreateContinuationFor` called `CreateContinuingFrame(frame, this)`. `frame->Type()` is `InputButtonControl` or `ColorControl`, which have no branch in `CreateContinuingFrame`. That type is unsplittable, so it should never have reported an incomplete status.
reported failure: "Hit MOZ_CRASH(unexpected frame type) at /builds/worker/checkouts/gecko/layout/base/nsCSSFrameConstructor.cpp:8053"
what the report's values imply: the stack runs ReflowBlockFrame (#3) → CreateContinuationFor (#2) → CreateContinuingFrame (#1). The child's reflow status was therefore incomplete, and its type was not one of the handled ones. The Form Controls component points at a form-control frame.
what was invalid but not visible at the crash line: the reflow status returned by the child's `Reflow`. `ButtonControlFrame` inherits `nsBlockFrame::Reflow`, which can return Incomplete when the available block-size is finite (for example, inside multicol). The status is not visible at the crash line.

## Where it should have been established
file: layout/forms/ButtonControlFrame.cpp
function: ButtonControlFrame::Reflow (missing override)
line: 35
also touched: layout/forms/ButtonControlFrame.h
why it fails: `nsComboboxControlFrame::Reflow` calls `aStatus.Reset()` after the block reflow, with the comment "We're always complete and we don't support overflow containers". Its siblings `InputButtonControlFrame` and `nsColorControlFrame` share the same `ButtonControlFrame` base and have no Reflow override. They return `nsBlockFrame`'s Incomplete status unchanged when fragmented, for example under a multicol column with finite available block-size.

## Explanation
`ButtonControlFrame` subclasses are replaced, unsplittable leaf frames, and `CreateContinuingFrame` has no case for them. Only the combobox forced its status to complete. When an `<input type=button>` or `<input type=color>` is reflowed with finite available block-size in a column, `nsBlockFrame::Reflow` can report Incomplete. `ReflowBlockFrame` then calls `CreateContinuationFor`, which reaches `CreateContinuingFrame` and hits `MOZ_CRASH`.

## Patch summary
Add a `ButtonControlFrame::Reflow` override that calls `nsBlockFrame::Reflow` and then resets the status. This makes the guarantee the combobox already had apply to every `ButtonControlFrame` subclass.

## Where the patch executes
It runs at the end of the button frame's own Reflow, before the status returns to `nsBlockReflowContext::ReflowBlock` and `nsBlockFrame::ReflowBlockFrame`. The status is still Incomplete only inside the frame's own reflow. By the time the parent checks `IsFullyComplete()`, it is already Complete, so `CreateContinuationFor` is never called. This is in time.

## Why a fix at the crash site would not work
A fix at the crash site would be wrong. Adding a branch to `CreateContinuingFrame` would create continuations of frames that were never meant to fragment. The fault is that the frame reported an incomplete status when it cannot be split.

## Confidence
medium. I did not determine whether the crashing frame was `InputButtonControl` or `ColorControl`, since the report gives no frame type. Both fit the same cause, and this patch covers both. I did not build or run the tree.

## Edit
FILE: layout/forms/ButtonControlFrame.h
<<<<<<< SEARCH
  nsContainerFrame* GetContentInsertionFrame() override { return this; }
  nsresult HandleEvent(nsPresContext* aPresContext,
=======
  nsContainerFrame* GetContentInsertionFrame() override { return this; }
  void Reflow(nsPresContext* aPresContext, ReflowOutput& aDesiredSize,
              const ReflowInput& aReflowInput,
              nsReflowStatus& aStatus) override;
  nsresult HandleEvent(nsPresContext* aPresContext,
>>>>>>> REPLACE

FILE: layout/forms/ButtonControlFrame.cpp
<<<<<<< SEARCH
nsresult ButtonControlFrame::HandleEvent(nsPresContext* aPresContext,
=======
void ButtonControlFrame::Reflow(nsPresContext* aPresContext,
                                ReflowOutput& aDesiredSize,
                                const ReflowInput& aReflowInput,
                                nsReflowStatus& aStatus) {
  nsBlockFrame::Reflow(aPresContext, aDesiredSize, aReflowInput, aStatus);
  // We're always complete and we don't support overflow containers, so we
  // shouldn't ever have a next-in-flow.
  aStatus.Reset();
}

nsresult ButtonControlFrame::HandleEvent(nsPresContext* aPresContext,
>>>>>>> REPLACE
