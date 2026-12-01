## Anchoring frame
frame: #0
file:line: dom/workers/WorkerPrivate.h:937
source line:     return *mLoadInfo.mCSPInfo;

## Violated condition
proposition: WorkerPrivate::mLoadInfo.mCSPInfo is non-null at the point WorkerPrivate::GetCSPInfo() dereferences it
reported failure: EXCEPTION_ACCESS_VIOLATION_READ
what the report's values imply: none given (no address/index/size reported), but the read access violation at a UniquePtr dereference is consistent with a null or otherwise invalid pointer being dereferenced
what was invalid but not visible at the crash line: the calling code assumed there is a current WorkerPrivate associated with the thread and that it has a valid CSPInfo; both assumptions can be false during worker JSContext teardown/stable-state events

## Where it should have been established
file: dom/security/trusted-types/TrustedTypeUtils.cpp
function: mozilla::dom::TrustedTypeUtils::GetTrustedTypesCompliantString<ExpectedType>(...)
line: 488-489 (worker path)
why it fails: the function calls GetCurrentThreadWorkerPrivate() and then unconditionally calls workerPrivate->GetCSPInfo(); however GetCurrentThreadWorkerPrivate() explicitly returns nullptr when the CycleCollectedJSContext is gone or no longer a WorkerJSContext (e.g. during stable state events during ~CycleCollectedJSContext()), so TrustedTypeUtils fails to establish the precondition that workerPrivate exists before accessing CSPInfo

## Explanation
On the worker-global path, TrustedTypeUtils uses GetCurrentThreadWorkerPrivate() to reach CSP policy information. During worker JSContext teardown, GetCurrentThreadWorkerPrivate() can return null, but TrustedTypeUtils dereferences it anyway, reaching WorkerPrivate::GetCSPInfo(), which dereferences mLoadInfo.mCSPInfo and triggers an access violation. Treating the missing WorkerPrivate as “no Trusted Types enforcement possible” matches other early-return behavior in this file.

## Patch summary
Add a null check for GetCurrentThreadWorkerPrivate() in both places where TrustedTypeUtils queries worker CSPInfo, and if it is null, return the existing “no enforcement” value (pass-through for string conversion / allow compilation).

## Where the patch executes
The new checks run immediately after GetCurrentThreadWorkerPrivate() returns, before any call to WorkerPrivate::GetCSPInfo(); this is before the first point where the condition (non-null workerPrivate / CSPInfo) becomes required, so it runs in time.

## Why a fix at the crash site would not work
Adding a guard inside WorkerPrivate::GetCSPInfo() would only mask a broader misuse (callers treating CSPInfo as always available on worker threads) and would not address the primary invalid assumption that a current WorkerPrivate always exists; the correct place to handle the optional nature of GetCurrentThreadWorkerPrivate() is at its call site.

## Plan history
Initial hypothesis (missing null check on GetCurrentThreadWorkerPrivate in TrustedTypeUtils) remained unchanged.
