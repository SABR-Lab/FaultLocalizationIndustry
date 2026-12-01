## Anchoring frame
frame: #0
file:line: layout/generic/nsFloatManager.cpp:410
source line:   aState->mLineLeft = mLineLeft;

## Violated condition
proposition: aReflowInput.mFloatManager is non-null at nsBlockFrame::Reflow when it calls aReflowInput.mFloatManager->PushState(&floatManagerState)
reported failure: crash at null [@ nsFloatManager::PushState]
what the report's values imply: no address/value was provided; the signature and "crash at null" indicate a null receiver (`this`) for PushState, i.e. nsBlockFrame::Reflow called PushState through a null mFloatManager.
what was invalid but not visible at the crash line: the `this` pointer (nsFloatManager instance) was null; the crash line only shows dereference of `aState` and member reads, but `mLineLeft` access requires a valid `this`.

## Where it should have been established
file: layout/generic/nsBlockFrame.cpp
function: nsBlockFrame::Reflow
line: 1467-1477 (float manager creation) and 1567 (PushState use)
why it fails: nsBlockFrame::Reflow only creates a float manager when `needFloatManager` is true (`autoFloatManager.CreateFloatManager(...)`). However, the text-wrap: balance retry loop unconditionally calls `aReflowInput.mFloatManager->PushState(...)` and later `PopState(...)`. When `needFloatManager` is false, `aReflowInput.mFloatManager` remains null, so the unconditional PushState call dereferences null.

## Explanation
When `text-wrap: balance` is enabled, nsBlockFrame::Reflow enters a trial reflow loop that saves the float manager state so it can restore it between iterations. But blocks that don't need float management will not have a float manager created, leaving `aReflowInput.mFloatManager` as null. The trial loop still calls `PushState` on that null pointer, and the crash occurs when PushState attempts to read `mLineLeft` through a null `this`.

## Patch summary
Guard the PushState/PopState calls in the balance trial loop so they execute only when `aReflowInput.mFloatManager` is non-null.

## Where the patch executes
The added null checks run in nsBlockFrame::Reflow immediately before the first attempted `aReflowInput.mFloatManager->PushState(...)` and at each attempted `PopState(...)`, i.e. before the condition (non-null float manager) would be violated, so it runs in time.

## Why a fix at the crash site would not work
nsFloatManager::PushState cannot safely check `this` for null because calling a method already requires dereferencing the pointer to make the call; the fix must be at the call site (nsBlockFrame::Reflow) where the null pointer is still observable.

## Plan history
Hypothesis did not change.
