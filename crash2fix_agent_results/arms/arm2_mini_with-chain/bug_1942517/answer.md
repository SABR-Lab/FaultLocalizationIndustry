## Anchoring frame
frame: #0
file:line: dom/security/trusted-types/TrustedTypeUtils.cpp:489
source line: const mozilla::ipc::CSPInfo& cspInfo = workerPrivate->GetCSPInfo();

## Violated condition
proposition: workerPrivate->mLoadInfo.mCSPInfo is non-null at the moment WorkerPrivate::GetCSPInfo() (dom/workers/WorkerPrivate.h:937) executes `return *mLoadInfo.mCSPInfo;`
reported failure: EXCEPTION_ACCESS_VIOLATION_READ
what the report's values imply: no address/index/size values were provided; the stack shows a read fault while dereferencing a UniquePtr (WorkerPrivate::GetCSPInfo -> UniquePtr::operator*)
what was invalid but not visible at the crash line: WorkerPrivate::mLoadInfo.mCSPInfo was null, but TrustedTypeUtils.cpp:489 only shows the `workerPrivate` local, not the member state being dereferenced.

## Where it should have been established
file: dom/workers/WorkerLoadInfo.cpp
function: WorkerLoadInfo::SetPrincipalsAndCSPOnMainThread
line: 107
why it fails: when `aCsp`/`mCSP` is null, the function sets default eval/wasm flags but does not allocate `mCSPInfo`, leaving it null for the lifetime of the WorkerLoadInfo. Later code on the worker thread assumes `mCSPInfo` always exists and dereferences it.

## Explanation
TrustedTypeUtils::GetTrustedTypesCompliantString takes a worker path (non-window global) and retrieves CSP state via `GetCurrentThreadWorkerPrivate()->GetCSPInfo()`. WorkerPrivate::GetCSPInfo returns a reference by dereferencing `mLoadInfo.mCSPInfo` without checking for null. If the worker was initialized without a CSP object (so `WorkerLoadInfo::SetPrincipalsAndCSPOnMainThread` took its `else` branch), `mCSPInfo` was never created and the dereference crashes.

## Patch summary
Always allocate an empty `CSPInfo` in `WorkerLoadInfo::SetPrincipalsAndCSPOnMainThread` even when there is no CSP object, so `WorkerPrivate::GetCSPInfo()` can safely return a reference.

## Where the patch executes
The new allocation executes during worker load info initialization on the main thread (inside SetPrincipalsAndCSPOnMainThread) before the worker thread runs code that may call TrustedTypeUtils and before `mCSPInfo` can be observed; it therefore runs while the state is still being established.

## Why a fix at the crash site would not work
A null-check inside `WorkerPrivate::GetCSPInfo()` would need to change its API (it returns a reference) or fabricate a static/default object, and it would paper over the fact that `WorkerLoadInfo` is expected to carry a thread-safe serialized CSP representation. Establishing `mCSPInfo` at initialization keeps the invariant in the data model instead of adding scattered guards.

## Plan history
The hypothesis did not change.
