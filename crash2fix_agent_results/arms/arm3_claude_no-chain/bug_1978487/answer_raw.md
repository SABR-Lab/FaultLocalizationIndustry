## Anchoring frame
frame: #1
file:line: layout/base/nsCSSFrameConstructor.cpp:8041
source line: `    MOZ_CRASH("unexpected frame type");`

(The report says line 8053, but the checked-out file has the crash at 8041. Line 8053 is a comment.)

## Violated condition
proposition: In `nsBlockFrame::ReflowBlockFrame` (nsBlockFrame.cpp:4738), the child `frame` reflowed with a status that is not fully complete, even though its frame type (a button-like form control) has no branch in `CreateContinuingFrame`. A monolithic form control must always report a fully-complete status, so `CreateContinuationFor` should never be called for it.
reported failure: "Hit MOZ_CRASH(unexpected frame type)"
what the report's values imply: `CreateContinuingFrame` was called for a frame whose `Type()` is none of the handled types. The component is Layout: Form Controls, and the caller is a block's `ReflowBlockFrame` creating a continuation of a block-level child. That fits `InputButtonControl` or `ColorControl`. `ComboboxControl` is excluded because its `Reflow` already resets the status.
what was invalid but not visible at the crash line: the child's `nsReflowStatus` after its `Reflow`. It was Incomplete or OverflowIncomplete because the column-set (fragmentation) context gave it a constrained available block-size, and nothing reset it.

## Where it should have been established
file: layout/forms/ButtonControlFrame.cpp
function: ButtonControlFrame::Reflow (new override)
line: 35
also touched: layout/forms/ButtonControlFrame.h
why it fails: `ButtonControlFrame` is the base class of `InputButtonControlFrame`, `nsColorControlFrame` and `nsComboboxControlFrame`. All three derive from `nsBlockFrame` and are replaced, monolithic controls. Only `nsComboboxControlFrame::Reflow` (and `nsFileControlFrame::Reflow`) reset the status to complete. The input-button and color-control frames inherit `nsBlockFrame::Reflow` unchanged. Inside a multicol that is short on block-size, they can return an incomplete status.

## Explanation
A button-like `<input>` or color input sits inside a column set and is reflowed with a constrained available block-size. `nsBlockFrame::Reflow` can return an incomplete status for it. The parent block's `ReflowBlockFrame` sees `!IsFullyComplete()` and calls `CreateContinuationFor`, which calls `nsCSSFrameConstructor::CreateContinuingFrame`. That function has no branch for `InputButtonControl` or `ColorControl`, so it hits `MOZ_CRASH`. Resetting the status at the end of the control's own `Reflow`, as the combobox and file control already do, stops the parent from ever requesting a continuation.

## Patch summary
Add a `ButtonControlFrame::Reflow` override. It calls `nsBlockFrame::Reflow` and then resets the status, so every button-like control is monolithic.

## Where the patch executes
It runs at the end of the control's own `Reflow`. That is before `ReflowBlockFrame` examines `frameReflowStatus` at nsBlockFrame.cpp:4737 and before `CreateContinuationFor` is called. The status is still being produced there, so the fix runs in time.

## Why a fix at the crash site would not work
Adding a `CreateContinuingFrame` branch for these types would create continuations of controls that are meant to be unsplittable. Their anonymous content and `Init` logic don't support that. The crash is the symptom, and the real defect is that the frame reports itself as fragmentable.

## Confidence
medium. I did not confirm which of `InputButtonControl` or `ColorControl` the crash involved, since the report doesn't give the frame type. Both lack the status reset, and the one fix covers both. I did not build or run anything.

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

  // Button-like form controls are monolithic and cannot be split, so our
  // reflow status should be fully-complete.
  aStatus.Reset();
}

nsresult ButtonControlFrame::HandleEvent(nsPresContext* aPresContext,
>>>>>>> REPLACE
