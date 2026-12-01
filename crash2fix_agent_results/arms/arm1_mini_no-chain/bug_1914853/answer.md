## Anchoring frame
frame: #0
file:line: dom/credentialmanagement/identity/IdentityCredential.cpp:501
source line:         rv = NS_NewURI(getter_AddRefs(idpURI), idpConfig.mOrigin.Value());

## Violated condition
proposition: aOptions.mProviders.WasPassed() is true at the point IdentityCredential::CollectFromCredentialStoreInMainProcess executes `aOptions.mProviders.Value()` (IdentityCredential.cpp:529)
reported failure: MOZ_RELEASE_ASSERT(isSome())
what the report's values imply: none given
what was invalid but not visible at the crash line: aOptions.mProviders' internal Maybe was empty (isSome()==false), so Optional_base::Value() dereferenced it.

## Where it should have been established
file: dom/credentialmanagement/identity/IdentityCredential.cpp
function: mozilla::dom::IdentityCredential::CollectFromCredentialStoreInMainProcess
line: 529
why it fails: CollectFromCredentialStoreInMainProcess unconditionally iterated `aOptions.mProviders.Value()` in its effectiveType filtering loop, even though `mProviders` is optional and earlier code only guards some uses of it. When the caller passes options without providers, the Optional has no value and the release assert fires.

## Explanation
GetCredentialInMainProcess can call CollectFromCredentialStoreInMainProcess with request options that omit `providers`. CollectFromCredentialStoreInMainProcess correctly checks `WasPassed()` for building `idpPrincipals`, but then later runs an unconditional `for (const auto& idpConfig : aOptions.mProviders.Value())` to filter by effectiveType, which dereferences an empty Optional and triggers the MOZ_RELEASE_ASSERT in Maybe::operator*.

## Patch summary
Guard the effectiveType filtering loop with `if (aOptions.mProviders.WasPassed())` so Value() is only called when providers were actually passed.

## Where the patch executes
In CollectFromCredentialStoreInMainProcess, before the first dereference of `aOptions.mProviders.Value()` in the effectiveType filtering loop; it runs while the Optional is still in its original (possibly-empty) state, so it prevents the invalid dereference.

## Why a fix at the crash site would not work
The crash site is the dereference inside Optional_base::Value()/Maybe::operator*; the correct fix is to avoid calling Value() unless WasPassed() is true, which must be done at the caller using the Optional.

## Plan history
Hypothesis did not change.
