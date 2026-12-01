Both Trusted Types call sites dereference `mCSPInfo`, which is null for any worker created without a CSP. I'm adding a `HasCSPInfo()` accessor and checking it at both sites.

## Anchoring frame
frame: #0
file:line: dom/security/trusted-types/TrustedTypeUtils.cpp:489
source line:     const mozilla::ipc::CSPInfo& cspInfo = workerPrivate->GetCSPInfo();

## Violated condition
proposition: `workerPrivate->mLoadInfo.mCSPInfo` is non-null when `GetTrustedTypesCompliantString` calls `workerPrivate->GetCSPInfo()` for a worker global. It is null, so `*mLoadInfo.mCSPInfo` dereferences a null `UniquePtr`.
reported failure: EXCEPTION_ACCESS_VIOLATION_READ in `WorkerPrivate::GetCSPInfo`
what the report's values imply: none given
what was invalid but not visible at the crash line: the receiver's member `mLoadInfo.mCSPInfo`. `workerPrivate` itself is fine, and the stack passes through `UniquePtr::operator*`/`get()`.

## Where it should have been established
file: dom/security/trusted-types/TrustedTypeUtils.cpp
function: GetTrustedTypesCompliantString (the `else` branch for worker globals)
line: 489
also touched: dom/workers/WorkerPrivate.h
why it fails: `mCSPInfo` is only created when a CSP exists. The places that create it are `WorkerLoadInfo::SetPrincipalsAndCSPOnMainThread` (inside `if (mCSP)`), `WorkerPrivate::SetCsp` (returns early on a null CSP), `SetCSPFromHeaderValues` and `RemoteWorkerChild`. A worker with no CSP therefore keeps a null `mCSPInfo`. The Trusted Types code assumes it is always set and calls `GetCSPInfo()`, which dereferences it unconditionally.

## Explanation
`DOMParser.parseFromString` in a worker with no CSP calls `GetTrustedTypesCompliantString` with a worker global. `piDOMWindowInner` is null, so the worker branch runs and calls `workerPrivate->GetCSPInfo()`. That returns `*mLoadInfo.mCSPInfo` on a null `UniquePtr`, which faults. A worker with no CSP has no `require-trusted-types-for` directive, so the correct result is "not required", the same as the `NONE` path.

## Patch summary
Add `WorkerPrivate::HasCSPInfo()`. In the two Trusted Types worker branches, treat a missing `CSPInfo` as "no requireTrustedTypesFor directive", before `GetCSPInfo()` is called.

## Where the patch executes
It runs immediately before the `GetCSPInfo()` call, while `workerPrivate` is still valid and before the null dereference. So it runs in time. It reads only the `mCSPInfo` pointer, not the invalid dereferenced state.

## Why a fix at the crash site would not work
A fix inside `GetCSPInfo()` has no valid `CSPInfo` to return, because it returns a reference. The caller must decide what a missing CSP means. The callers' context is where "no CSP means Trusted Types not required" is known, so the guard belongs there.

## Confidence
medium. I did not check whether every worker creation path can leave `mCSPInfo` null. `Clients.cpp:232` has the same unguarded `GetCSPInfo()` call, and I left it alone because it is outside this crash.

## Edit
FILE: dom/workers/WorkerPrivate.h
<<<<<<< SEARCH
  const mozilla::ipc::CSPInfo& GetCSPInfo() const {
    return *mLoadInfo.mCSPInfo;
  }
=======
  bool HasCSPInfo() const { return !!mLoadInfo.mCSPInfo; }

  const mozilla::ipc::CSPInfo& GetCSPInfo() const {
    return *mLoadInfo.mCSPInfo;
  }
>>>>>>> REPLACE

FILE: dom/security/trusted-types/TrustedTypeUtils.cpp
<<<<<<< SEARCH
    WorkerPrivate* workerPrivate = GetCurrentThreadWorkerPrivate();
    const mozilla::ipc::CSPInfo& cspInfo = workerPrivate->GetCSPInfo();
    requireTrustedTypesForDirectiveState =
=======
    WorkerPrivate* workerPrivate = GetCurrentThreadWorkerPrivate();
    if (!workerPrivate->HasCSPInfo()) {
      return GetAsString(aInput);
    }
    const mozilla::ipc::CSPInfo& cspInfo = workerPrivate->GetCSPInfo();
    requireTrustedTypesForDirectiveState =
>>>>>>> REPLACE

FILE: dom/security/trusted-types/TrustedTypeUtils.cpp
<<<<<<< SEARCH
    WorkerPrivate* workerPrivate = GetCurrentThreadWorkerPrivate();
    const mozilla::ipc::CSPInfo& cspInfo = workerPrivate->GetCSPInfo();
    if (cspInfo.requireTrustedTypesForDirectiveState() ==
=======
    WorkerPrivate* workerPrivate = GetCurrentThreadWorkerPrivate();
    if (!workerPrivate->HasCSPInfo()) {
      return true;
    }
    const mozilla::ipc::CSPInfo& cspInfo = workerPrivate->GetCSPInfo();
    if (cspInfo.requireTrustedTypesForDirectiveState() ==
>>>>>>> REPLACE
