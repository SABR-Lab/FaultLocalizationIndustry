## Anchoring frame
frame: #0
file:line: dom/credentialmanagement/identity/IdentityCredential.cpp:501
source line: `        rv = NS_NewURI(getter_AddRefs(idpURI), idpConfig.mOrigin.Value());`

## Violated condition
proposition: `aOptions.mProviders.WasPassed()` was false when `aOptions.mProviders.Value()` was called in `CollectFromCredentialStoreInMainProcess`, so the `Maybe` inside the `Optional` was empty.
reported failure: `MOZ_RELEASE_ASSERT(isSome())` in `Maybe<T>::operator*`, reached through `Optional_base<T>::Value`.
what the report's values imply: none given. The crash is an `Optional::Value()` call on an unset `Optional`, and the `Optional<nsTString<char>>` instantiation matches a string member.
what was invalid but not visible at the crash line: line 501 is guarded by `idpConfig.mOrigin.WasPassed()`, so it can't fire on its own. The unguarded `aOptions.mProviders.Value()` at line 529 can. The optimized build attributes the inlined `Value()` to the nearby line 501. `mProviders` comes from content over IPC and may legitimately be unset.

## Where it should have been established
file: dom/credentialmanagement/identity/IdentityCredential.cpp
function: IdentityCredential::CollectFromCredentialStoreInMainProcess
line: 529
also touched: none
why it fails: the first loop (line 497) checks `mProviders.WasPassed()`. The second loop at line 529 iterates `aOptions.mProviders.Value()` with no check. When `mProviders` is not passed, the first block is skipped and the second loop asserts.

## Explanation
A `navigator.credentials.get({identity: {...}})` request without `providers` reaches the main process through `RecvGetIdentityCredential` and `GetCredentialInMainProcess`. `CollectFromCredentialStoreInMainProcess` skips the first loop because it checks `WasPassed()`. It then reaches the second loop over `mProviders.Value()` for `effectiveType` lookups without that check. `Optional::Value()` dereferences an empty `Maybe` and the release assert fires.

## Patch summary
Guard the second `mProviders` loop with `WasPassed()`, the same check the first loop uses. When `mProviders` is unset, no type-specific lookups are done.

## Where the patch executes
The guard runs in `CollectFromCredentialStoreInMainProcess`, before `mProviders.Value()` is evaluated at line 529. That is before the empty `Maybe` is dereferenced, so it runs in time.

## Why a fix at the crash site would not work
A fix at the crash site is correct because the crash site is the unguarded dereference. The loop already has an established-then-used pattern at line 497, and the second loop simply lacks it.

## Confidence
medium. The stack's line 501 doesn't match the unguarded access I found, so I'm inferring that the inlined `Value()` belongs to line 529. I couldn't confirm this without the binary. I found no other unguarded `Value()` on `mProviders` or `mOrigin` in this function.

## Edit
FILE: dom/credentialmanagement/identity/IdentityCredential.cpp
<<<<<<< SEARCH
  for (const auto& idpConfig : aOptions.mProviders.Value()) {
    if (idpConfig.mEffectiveType.WasPassed() &&
        idpConfig.mEffectiveType.Value() != "") {
      nsTArray<mozilla::dom::IPCIdentityCredential> typeMatches;
      rv = icStorageService->GetIdentityCredentialsOfType(
          idpConfig.mEffectiveType.Value(), typeMatches);
      if (NS_FAILED(rv)) {
        return GetIPCIdentityCredentialsPromise::CreateAndReject(rv, __func__);
      }
      fromStore.AppendElements(std::move(typeMatches));
    }
  }
=======
  if (aOptions.mProviders.WasPassed()) {
    for (const auto& idpConfig : aOptions.mProviders.Value()) {
      if (idpConfig.mEffectiveType.WasPassed() &&
          idpConfig.mEffectiveType.Value() != "") {
        nsTArray<mozilla::dom::IPCIdentityCredential> typeMatches;
        rv = icStorageService->GetIdentityCredentialsOfType(
            idpConfig.mEffectiveType.Value(), typeMatches);
        if (NS_FAILED(rv)) {
          return GetIPCIdentityCredentialsPromise::CreateAndReject(rv,
                                                                   __func__);
        }
        fromStore.AppendElements(std::move(typeMatches));
      }
    }
  }
>>>>>>> REPLACE
