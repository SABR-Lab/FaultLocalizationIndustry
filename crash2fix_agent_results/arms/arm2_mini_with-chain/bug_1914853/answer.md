## Anchoring frame
frame: #0
file:line: dom/credentialmanagement/identity/IdentityCredential.cpp:501
source line: rv = NS_NewURI(getter_AddRefs(idpURI), idpConfig.mOrigin.Value());

## Violated condition
proposition: aOptions.mProviders.WasPassed() is true at the point IdentityCredential::CollectFromCredentialStoreInMainProcess() evaluates aOptions.mProviders.Value() (IdentityCredential.cpp:529)
reported failure: `MOZ_RELEASE_ASSERT(isSome())`
what the report's values imply: none given
what was invalid but not visible at the crash line: the Optional backing aOptions.mProviders (mImpl inside Optional_base) was empty (isSome() false) when Value() tried to dereference it

## Where it should have been established
file: dom/credentialmanagement/identity/IdentityCredential.cpp
function: IdentityCredential::CollectFromCredentialStoreInMainProcess
line: 529
why it fails: the code correctly guards the first use of aOptions.mProviders.Value() with `if (aOptions.mProviders.WasPassed())` (line 497), but later unconditionally iterates `for (... : aOptions.mProviders.Value())` (line 529). If providers was not passed, Value() asserts.

## Explanation
CollectFromCredentialStoreInMainProcess first checks whether the `providers` sequence was passed before building `idpPrincipals`. However, it later does a second pass over `aOptions.mProviders.Value()` to collect credentials by `effectiveType` without repeating the `WasPassed()` guard. When callers send IdentityCredentialRequestOptions without `providers` set, that second loop dereferences an empty Optional, triggering `MOZ_RELEASE_ASSERT(isSome())` inside `Maybe::operator*`.

## Patch summary
Guard the second loop over `aOptions.mProviders.Value()` with `if (aOptions.mProviders.WasPassed())` so we only access the Optional when it contains a value.

## Where the patch executes
The new `if (aOptions.mProviders.WasPassed())` runs immediately before the previously-unconditional `aOptions.mProviders.Value()` call in CollectFromCredentialStoreInMainProcess, i.e. before the Optional is dereferenced, so it runs in time to prevent the assert.

## Why a fix at the crash site would not work
A fix inside Optional_base::Value()/Maybe::operator* would just weaken the invariant they enforce. The correct fix is to avoid calling Value() on an unset Optional at the call site.

## Plan history
Unchanged.
