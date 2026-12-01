## Anchoring frame
frame: #0
file:line: layout/generic/nsFloatManager.cpp:410
source line: aState->mLineLeft = mLineLeft;

## Violated condition
proposition: aReflowInput.mFloatManager is non-null at the point nsBlockFrame::Reflow calls aReflowInput.mFloatManager->PushState(&floatManagerState)
reported failure: crash at null [@ nsFloatManager::PushState]
what the report's values imply: none given
what was invalid but not visible at the crash line: the implicit receiver `this` for nsFloatManager::PushState was null because nsBlockFrame::Reflow called the method through a null aReflowInput.mFloatManager

## Where it should have been established
file: layout/generic/nsBlockFrame.cpp
function: nsBlockFrame::Reflow
line: 1473-1476 and 1567
why it fails: nsAutoFloatManager only creates/installs a float manager when `needFloatManager = BlockNeedsFloatManager(this)` is true (line 1473-1476), but the text-wrap:balance retry loop unconditionally does `aReflowInput.mFloatManager->PushState(...)` / `PopState(...)` (line 1567 etc). On the path where `needFloatManager` is false and no float manager exists, mFloatManager remains null and the call crashes.

## Explanation
In nsBlockFrame::Reflow we create a float manager only for blocks that need float handling (BlockNeedsFloatManager). The text-wrap:balance trial-reflow loop saves and restores float-manager state on each iteration, but it does so without checking whether a float manager was created. For blocks where `needFloatManager` is false, `aReflowInput.mFloatManager` is null, so calling PushState dereferences a null receiver and crashes in nsFloatManager::PushState.

## Patch summary
Guard the PushState/PopState calls in the text-wrap:balance retry loop with `if (needFloatManager)` so they are only executed when a float manager has been created and installed.

## Where the patch executes
The new `if (needFloatManager)` checks run in nsBlockFrame::Reflow immediately before the first call that can dereference the float manager (the PushState at line 1567), i.e. before the condition becomes false/observable; this prevents calling through a null mFloatManager.

## Why a fix at the crash site would not work
A guard inside nsFloatManager::PushState cannot help because the crash is the call through a null `this` pointer; control never reaches any code that could check `this` before dereference.

## Plan history
Hypothesis did not change.
