## Anchoring frame
frame: #0
file:line: dom/base/nsFrameLoader.cpp:760
source line:   rv = CheckURILoad(mURIToLoad, mTriggeringPrincipal);

## Violated condition
proposition: At the recheck on line 760, `mOwnerContent` is non-null and `mURIToLoad` is non-null. `CheckURILoad` dereferences `mOwnerContent` at lines 801 and 806 and passes `aURI` to `CheckLoadURIWithPrincipal`. One or both of these no longer holds at that point.
reported failure: not stated (the report shows only a crash in `nsFrameLoader::CheckURILoad` called from line 760)
what the report's values imply: none given
what was invalid but not visible at the crash line: The receiver state, `mOwnerContent` (and possibly `mURIToLoad` or `mDestroyCalled`). `ReallyStartLoadingInternal` checked these only at its entry (line 647). `MaybeCreateDocShell()` then runs script-capable code and can undo them before line 760.

## Where it should have been established
file: dom/base/nsFrameLoader.cpp
function: nsFrameLoader::ReallyStartLoadingInternal
line: 759
also touched: none
why it fails: The entry check on line 647 is the only place the state is verified. `MaybeCreateDocShell()` (line 742) calls `docShell->Initialize`, `ReallyLoadFrameScripts` and `UpdateParentTarget`, which can re-enter script and events. Re-entry can reach `StartDestroy`, which sets `mDestroyCalled` and calls `SetOwnerContent(nullptr)`, or can clear `mURIToLoad`. `MaybeCreateDocShell` still returns success, so line 760 runs with the entry-time assumptions no longer true.

## Explanation
`ReallyStartLoadingInternal` validates `mOwnerContent` and `mURIToLoad` at entry. It then calls `MaybeCreateDocShell()`, which runs script-capable initialisation. During that call the frameloader can be destroyed, which nulls `mOwnerContent`, or `mURIToLoad` can be cleared. Line 760 then calls `CheckURILoad`, which dereferences `mOwnerContent->NodePrincipal()` and `mOwnerContent->OwnerDoc()` and passes a possibly-null URI to the security manager. The result is a null dereference in `CheckURILoad`.

## Patch summary
Re-validate `mOwnerContent`, `mURIToLoad` and `mDestroyCalled` after `MaybeCreateDocShell()` and the pending-switch return, immediately before the recheck, and return an error if any is invalid.

## Where the patch executes
It runs in `ReallyStartLoadingInternal` after `MaybeCreateDocShell()` and before the `CheckURILoad` call on line 760. That is after the state can first become invalid and before it is used, so it runs in time. The pending-switch path returns earlier and never reaches `CheckURILoad`.

## Why a fix at the crash site would not work
Guarding inside `CheckURILoad` would be a symptom fix. `CheckURILoad` also has a legitimate caller in `LoadURI`, and the caller is the code that let the state go stale across the re-entrant call. Checking in the caller, just before the call, restores the entry invariant at the point it was lost.

## Confidence
medium. I did not identify which re-entrant path nulls `mOwnerContent`, and `mURIToLoad` is the alternative bad value. The static analysis marks frame #0 as the anchor, and the stack frames after it look mis-symbolised. The guard covers both candidates.

## Edit
FILE: dom/base/nsFrameLoader.cpp
<<<<<<< SEARCH
  // Just to be safe, recheck uri.
  rv = CheckURILoad(mURIToLoad, mTriggeringPrincipal);
=======
  // MaybeCreateDocShell can run script and re-enter, which may have destroyed
  // us (clearing mOwnerContent) or cleared the URI to load.
  NS_ENSURE_STATE(!mDestroyCalled && mOwnerContent && mURIToLoad);

  // Just to be safe, recheck uri.
  rv = CheckURILoad(mURIToLoad, mTriggeringPrincipal);
>>>>>>> REPLACE
