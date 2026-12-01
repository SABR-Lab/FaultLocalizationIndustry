## Anchoring frame
frame: #0
file:line: dom/workers/WorkerPrivate.h:937
source line:     return *mLoadInfo.mCSPInfo;

## Violated condition
proposition: `workerPrivate->mLoadInfo.mCSPInfo` was non-null when `TrustedTypeUtils::GetTrustedTypesCompliantString` called `GetCSPInfo()` on a worker thread. It was null.
reported failure: EXCEPTION_ACCESS_VIOLATION_READ
what the report's values imply: none given. A read fault inside `UniquePtr::operator*`/`get` on the `UniquePtr<CSPInfo>` member fits a null `mCSPInfo`.
what was invalid but not visible at the crash line: The receiver `workerPrivate` is valid. The member `mLoadInfo.mCSPInfo` was never created, because the worker was created with no CSP. The crash line only dereferences it.

## Where it should have been established
file: dom/workers/WorkerLoadInfo.cpp
function: WorkerLoadInfo::SetPrincipalsAndCSPOnMainThread
line: 126
also touched: none
why it fails: `mCSPInfo` is created only inside `if (mCSP)`. The `else` branch (no CSP) sets the eval flags but leaves `mCSPInfo` null. `WorkerPrivate::SetCsp` also returns early for a null CSP. `GetCSPInfo()` assumes the pointer is non-null, and the Trusted Types code calls it unconditionally for any worker global. `DOMParser.parseFromString` in a worker with no CSP therefore dereferences null.

## Explanation
A worker loaded with no CSP, for example a worker script with no CSP header whose parent has no CSP, goes through `SetPrincipalsAndCSPOnMainThread` with a null `aCsp`. That path leaves `mLoadInfo.mCSPInfo` null. Later the worker calls `DOMParser.parseFromString`, which reaches `GetTrustedTypesCompliantString`. The non-window branch calls `workerPrivate->GetCSPInfo()`, which does `*mLoadInfo.mCSPInfo` on the null `UniquePtr` and faults. The fix creates a default `CSPInfo` with `requireTrustedTypesForDirectiveState` set to NONE in the no-CSP branch. The caller then takes its existing `NONE` path and returns the plain string.

## Patch summary
In the no-CSP branch of `SetPrincipalsAndCSPOnMainThread`, allocate an empty `CSPInfo` and set its `requireTrustedTypesForDirectiveState` to NONE explicitly. `GetCSPInfo()` then never dereferences null.

## Where the patch executes
It runs on the main thread during worker load-info setup, before the worker thread starts and before any `GetCSPInfo()` call. The null pointer exists from that point, so the patch runs in time.

## Why a fix at the crash site would not work
A null check inside `GetCSPInfo()` cannot work, because it returns a reference and has nothing valid to return. A guard in `TrustedTypeUtils.cpp` would work for this frame. But `TrustedTypeUtils.cpp` has three `GetCSPInfo()` call sites and `Clients.cpp` has another, so that would need the same guard in several places. Establishing the invariant where the member is built fixes all of them.

## Confidence
medium. I did not confirm how the generated IPDL struct default-initializes the enum, so I set it explicitly. I did not check whether `StoreCSPOnClient` storing an empty `CSPInfo` for no-CSP workers changes client behavior. I also did not check the `RemoteWorkerChild` path, which builds `mCSPInfo` only when a CSP is present.

## Edit
FILE: dom/workers/WorkerLoadInfo.cpp
<<<<<<< SEARCH
  } else {
    mEvalAllowed = true;
    mReportEvalCSPViolations = false;
    mWasmEvalAllowed = true;
    mReportWasmEvalCSPViolations = false;
  }

  mLoadGroup = aLoadGroup;
=======
  } else {
    mEvalAllowed = true;
    mReportEvalCSPViolations = false;
    mWasmEvalAllowed = true;
    mReportWasmEvalCSPViolations = false;
    // Workers read the CSPInfo unconditionally (e.g. for Trusted Types), so
    // make sure one always exists, with no directives required.
    mCSPInfo = MakeUnique<CSPInfo>();
    mCSPInfo->requireTrustedTypesForDirectiveState() =
        RequireTrustedTypesForDirectiveState::NONE;
  }

  mLoadGroup = aLoadGroup;
>>>>>>> REPLACE
