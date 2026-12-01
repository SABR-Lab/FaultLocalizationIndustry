## Anchoring frame
frame: #0
file:line: layout/generic/nsFloatManager.cpp:410
source line:   aState->mLineLeft = mLineLeft;

## Violated condition
proposition: `aReflowInput.mFloatManager` (the `this` of `PushState`) is non-null when `nsBlockFrame::Reflow` calls `aReflowInput.mFloatManager->PushState(&floatManagerState)` at nsBlockFrame.cpp:1567. It was null, so the first member read in `PushState` faulted.
reported failure: "crash at null [@ nsFloatManager::PushState]"
what the report's values imply: The receiver is a null `nsFloatManager*`. `aState` is a stack local and is fine.
what was invalid but not visible at the crash line: `aReflowInput.mFloatManager` is null. Neither `PushState` nor its caller's line shows this.

## Where it should have been established
file: layout/generic/nsBlockFrame.cpp
function: nsBlockFrame::Reflow
line: 1473
also touched: none
why it fails: Reflow only creates a float manager when `BlockNeedsFloatManager(this)` is true. That is true if the block is a BFC, or if its parent exists and is not a float containing block. Otherwise the code assumes the parent's reflow input supplies a float manager. That assumption fails when the parent is a float containing block but passes no float manager. `PresShell::DoReflow` on a root with no inherited float manager is one such case. Nothing checks whether `aReflowInput.mFloatManager` is actually set. The trial-reflow loop then dereferences it unconditionally.

## Explanation
`BlockNeedsFloatManager` decides from frame-tree shape, not from whether the reflow input carries a manager. Here the block is not a BFC and its parent counts as a float containing block, so no manager is created. The reflow input still has a null `mFloatManager`. The `TrialReflow` loop calls `PushState` on it, which faults when it reads `mLineLeft`.

## Patch summary
Create a float manager when the reflow input has none, in addition to when `BlockNeedsFloatManager` says so. This also covers the later `PopState` calls and `BlockReflowState`.

## Where the patch executes
It runs at the top of `nsBlockFrame::Reflow`, at line 1473. That is before `TrialReflow` and before the `PushState` call at line 1567, which is the first dereference. `mFloatManager` is already null at that point. The patch sets it through `nsAutoFloatManager::CreateFloatManager`, so it runs in time.

## Why a fix at the crash site would not work
A null check inside `PushState` would be a check on a null `this`. Skipping the push would also leave the later `PopState` calls and `BlockReflowState`, which also need the manager, to dereference null. The manager has to exist before the reflow starts.

## Confidence
medium. I did not identify which parent frame supplies a null float manager. I did not check `nsAutoFloatManager` or `CreateFloatManager`, and I did not read the lines after 1567 that use the manager. The null receiver at line 1567 is established from the source.

## Edit
FILE: layout/generic/nsBlockFrame.cpp
<<<<<<< SEARCH
  bool needFloatManager = nsBlockFrame::BlockNeedsFloatManager(this);
  if (needFloatManager) {
=======
  bool needFloatManager = nsBlockFrame::BlockNeedsFloatManager(this) ||
                          !aReflowInput.mFloatManager;
  if (needFloatManager) {
>>>>>>> REPLACE
