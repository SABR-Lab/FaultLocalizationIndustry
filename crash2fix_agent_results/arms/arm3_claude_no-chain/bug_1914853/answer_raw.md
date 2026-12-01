## Anchoring frame
frame: #0
file:line: dom/credentialmanagement/identity/IdentityCredential.cpp:529
source line:   for (const auto& idpConfig : aOptions.mProviders.Value()) {

## Violated condition
proposition: `aOptions.mProviders.WasPassed()` is true when the loop at line 529 of `CollectFromCredentialStoreInMainProcess` calls `aOptions.mProviders.Value()`. It is false when the caller omitted `providers`.
reported failure: MOZ_RELEASE_ASSERT(isSome()) in Maybe<T>::operator*, reached through Optional_base::Value()
what the report's values imply: `mProviders` is an unset `Optional<Sequence<...>>`, so `Value()` asserts.
what was invalid but not visible at the crash line: The report's line 501 does not match the current source. At the checkout's line 501 the `Value()` call on `mOrigin` is already guarded by `WasPassed()`. The one unguarded `Value()` on an optional is the `mProviders` loop at line 529.

## Where it should have been established
file: dom/credentialmanagement/identity/IdentityCredential.cpp
function: IdentityCredential::CollectFromCredentialStoreInMainProcess
line: 529
also touched: none
why it fails: The first use of `mProviders` (line 497) is guarded with `WasPassed()`. The second loop (line 529) is not. A request with the lightweight pref enabled and no `providers` therefore reaches `Value()` on an unset Optional.

## Explanation
`GetCredentialInMainProcess` calls `CollectFromCredentialStoreInMainProcess` whenever the lightweight identity pref is on, whatever the options contain. `providers` is optional in `IdentityCredentialRequestOptions`. The first loop correctly skips it when absent. After the store lookup, the second loop iterates `aOptions.mProviders.Value()` unconditionally. That trips the release assert.

## Patch summary
Wrap the effective-type loop in an `if (aOptions.mProviders.WasPassed())` check, matching the guard on the first loop.

## Where the patch executes
It runs in `CollectFromCredentialStoreInMainProcess`, immediately before the `Value()` call at line 529. At that point `mProviders` is already unset, and the new check reads only `WasPassed()`, which is valid on an unset Optional. It therefore runs in time.

## Why a fix at the crash site would not work
A fix at the crash site is correct because the condition is local to this function. The `Optional` is legitimately unset for valid requests, and the first loop already handles that case in this function.

## Confidence
high. I did not inspect the callers or the IDL. The reported line number differs from the current source, but the only unguarded `Value()` on an optional in this function is the one patched.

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
