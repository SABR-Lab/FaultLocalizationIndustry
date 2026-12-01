Still working: the fault is in how a dynamic reflow root is chosen, and I'm writing up the fix now.

## Anchoring frame
frame: #0
file:line: layout/generic/nsFloatManager.cpp:410
source line:   aState->mLineLeft = mLineLeft;

## Violated condition
proposition: In nsBlockFrame::Reflow, `aReflowInput.mFloatManager` is non-null at line 1567 (`aReflowInput.mFloatManager->PushState(&floatManagerState)`). It was null, because the block was reflowed as a root, with a fresh ReflowInput that has no inherited float manager. `BlockNeedsFloatManager(this)` was also false, so `autoFloatManager.CreateFloatManager` never ran.
reported failure: "crash at null [@ nsFloatManager::PushState]"
what the report's values imply: The `this` pointer of PushState is null, so the float manager is null.
what was invalid but not visible at the crash line: The receiver `aReflowInput.mFloatManager` is invalid, not any member of it. A block that is not a BFC and whose parent is a float containing block was chosen as a dynamic reflow root. For such a block, a root reflow has no ancestor reflow input to supply a float manager.

## Where it should have been established
file: layout/generic/nsIFrame.cpp
function: nsIFrame::CanBeDynamicReflowRoot
line: 2454
also touched: none
why it fails: The `contain:layout` + contain-size-axes-both early return at line 2454 returns true before the check at line 2511, which rejects a non-BFC block frame. That check is what guarantees a block reflow root owns a float manager. When a block frame has NS_BLOCK_BFC unset despite that containment, it becomes NS_FRAME_DYNAMIC_REFLOW_ROOT. PresShell then reflows it directly, with no float manager from a parent.

## Explanation
A block that is a reflow root must be a BFC, so `BlockNeedsFloatManager` is true and it creates its own float manager. `CanBeDynamicReflowRoot` enforces this only on the non-containment path. The containment path returns true without checking NS_BLOCK_BFC. A non-BFC block can therefore be marked a dynamic reflow root. `ReflowInput::InitDynamicReflowRoot` sets the bit. `PresShell::DoReflow` then reflows that block with no parent reflow input. `nsBlockFrame::Reflow` skips float manager creation and dereferences the null `mFloatManager` in PushState. This happened during the flush triggered by `scrollBy` in a load handler.

## Patch summary
Apply the "non-BFC block frames cannot be reflow roots" rule to the containment early return as well.

## Where the patch executes
It runs in `CanBeDynamicReflowRoot`, called from `ReflowInput::InitDynamicReflowRoot` when the frame's ReflowInput is initialised. That is before any reflow of the frame can be initiated as a root, and before the condition (null float manager) can arise. It runs in time.

## Why a fix at the crash site would not work
A null check in PushState or at line 1567 would leave the root block reflowing without a float manager. Floats would then crash or misbehave later in the same reflow. The real error is choosing a non-BFC block as a reflow root.

## Confidence
medium. I did not determine which construct leaves NS_BLOCK_BFC unset while `IsContainLayout()` is true and both size axes are contained. It may be a stale bit from a `content-visibility` relevancy change, or a block frame class that skips the usual BFC setup. Either way, the added guard stops such a block from becoming a root.

## Edit
FILE: layout/generic/nsIFrame.cpp
<<<<<<< SEARCH
  if (display.IsContainLayout() && GetContainSizeAxes().IsBoth()) {
    return true;
  }
=======
  if (display.IsContainLayout() && GetContainSizeAxes().IsBoth()) {
    // A block frame that is a reflow root must own its float manager, which
    // only happens if it is a BFC (see nsBlockFrame::BlockNeedsFloatManager).
    return HasAnyStateBits(NS_BLOCK_BFC) || !IsBlockFrameOrSubclass();
  }
>>>>>>> REPLACE
