## Anchoring frame
frame: #0
file:line: dom/base/nsFrameLoader.cpp:760
source line:   rv = CheckURILoad(mURIToLoad, mTriggeringPrincipal);

## Violated condition
proposition: nsFrameLoader::ReallyStartLoadingInternal must only call CheckURILoad(mURIToLoad, mTriggeringPrincipal) when mURIToLoad is non-null.
reported failure: not stated (crash signature only: nsFrameLoader::CheckURILoad)
what the report's values imply: none given
what was invalid but not visible at the crash line: mURIToLoad can be null when ReallyStartLoadingInternal is invoked for the pending-switch (mPendingSwitchID) resume-redirected-load path.

## Where it should have been established
file: dom/base/nsFrameLoader.cpp
function: nsFrameLoader::ReallyStartLoadingInternal
line: 760
why it fails: the function allows entering with (mURIToLoad || mPendingSwitchID), but unconditionally performs a URI re-check using mURIToLoad. On the mPendingSwitchID path, mURIToLoad is expected to be null, so the function passes a null URI into CheckURILoad.

## Explanation
Document::MaybeInitializeFinalizeFrameLoaders calls nsFrameLoader::ReallyStartLoading(), which calls ReallyStartLoadingInternal(). ReallyStartLoadingInternal supports both a normal load (using mURIToLoad) and a pending-switch resume (using mPendingSwitchID). However, it always calls CheckURILoad(mURIToLoad, ...), even though on the pending-switch resume path mURIToLoad is not set, leading to a crash inside nsFrameLoader::CheckURILoad / security manager code.

## Patch summary
Skip the “recheck uri” call to CheckURILoad when executing the pending-switch resume path (mPendingSwitchID is set), since there is no mURIToLoad to validate there.

## Where the patch executes
The new guard runs inside nsFrameLoader::ReallyStartLoadingInternal, immediately before the call that was passing a null mURIToLoad into CheckURILoad; it therefore executes before the condition becomes false and prevents the invalid call.

## Why a fix at the crash site would not work
Adding checks inside CheckURILoad would paper over the fact that ReallyStartLoadingInternal is calling it in a mode where it has no URI to validate; the correct fix is to avoid making that call on the pending-switch path.

## Plan history
Initial hypothesis was that mURIToLoad can be null when mPendingSwitchID is set, and that ReallyStartLoadingInternal still calls CheckURILoad with mURIToLoad. The hypothesis did not change.
