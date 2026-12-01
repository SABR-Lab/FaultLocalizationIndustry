## Anchoring frame
frame: #0
file:line: dom/base/nsFrameLoader.cpp:760
source line:   rv = CheckURILoad(mURIToLoad, mTriggeringPrincipal);

## Violated condition
proposition: At the "recheck uri" call in ReallyStartLoadingInternal, `mOwnerContent` is non-null (and `mURIToLoad` is still set). CheckURILoad dereferences `mOwnerContent->OwnerDoc()->InnerWindowID()` and `mOwnerContent->NodePrincipal()` with no null check. This is a null-receiver crash inside CheckURILoad, in a member dereference.
reported failure: not stated
what the report's values imply: none given
what was invalid but not visible at the crash line: `mOwnerContent` (and possibly `mURIToLoad`) is a member of the frame loader. It was valid at function entry and was cleared in between, so the crash line shows no bad argument.

## Where it should have been established
file: dom/base/nsFrameLoader.cpp
function: nsFrameLoader::ReallyStartLoadingInternal
line: 759
also touched: none
why it fails: The `NS_ENSURE_STATE` at the top of the function checks `mURIToLoad`, `mOwnerContent` and `IsInComposedDoc()` once. Then `MaybeCreateDocShell()` runs, and it can run script or observers, for example when it creates the docshell and fires events. That code can call `Destroy()` on the frame loader or remove the owner. `Destroy()` nulls `mOwnerContent`, and it can also clear `mURIToLoad`. The function never re-checks either member before the second `CheckURILoad`.

## Explanation
Parsing runs through `nsHtml5TreeOperation` and `EndUpdate`. `RemoveScriptBlocker` then runs `MaybeInitializeFinalizeFrameLoaders`, which calls `ReallyStartLoading`. The entry check passes. `MaybeCreateDocShell` then re-enters script or observer code, which tears down the frame loader and nulls `mOwnerContent`. Execution continues past the pending-switch branch to `CheckURILoad(mURIToLoad, ...)`, which dereferences the now-null `mOwnerContent`.

## Patch summary
After the docshell is created and the pending-switch branch has returned, re-validate `mDestroyCalled`, `mOwnerContent` and `mURIToLoad`. This happens before the recheck call.

## Where the patch executes
The check runs immediately before `CheckURILoad`. That is after `MaybeCreateDocShell`, the last point that can invalidate the state, and before the first dereference of `mOwnerContent`. The condition is already false at that point, but the check reads only the members and returns before they are used.

## Why a fix at the crash site would not work
Guarding inside CheckURILoad would not restore the invariant. The caller would still go on to use `mURIToLoad` and `mOwnerContent` after it. The actual fault is that the entry check is stale after the re-entrant call, so the re-check belongs in the caller, where the state was first validated.

## Confidence
medium. I did not read `MaybeCreateDocShell` or `Destroy` in full to confirm the exact re-entrancy path. `mOwnerContent` being null at line 760 is the only way I found for the report's frames to crash inside CheckURILoad.

## Edit
FILE: dom/base/nsFrameLoader.cpp
<<<<<<< SEARCH
  // Just to be safe, recheck uri.
  rv = CheckURILoad(mURIToLoad, mTriggeringPrincipal);
=======
  // Creating the docshell can run script and tear down this frame loader, so
  // revalidate the state we checked on entry before using it again.
  NS_ENSURE_STATE(!mDestroyCalled && mOwnerContent && mURIToLoad);

  // Just to be safe, recheck uri.
  rv = CheckURILoad(mURIToLoad, mTriggeringPrincipal);
>>>>>>> REPLACE
