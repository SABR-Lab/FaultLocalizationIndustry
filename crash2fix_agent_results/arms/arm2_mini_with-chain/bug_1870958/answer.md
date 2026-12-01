## Anchoring frame
frame: #1
file:line: widget/ContentCache.cpp:271
source line:   AssertIfInvalid();

## Violated condition
proposition: In ContentCacheInChild::CacheCaret(), ContentCache::IsValid() must be true when AssertIfInvalid() is called (specifically: if mCaret.isSome(), then mSelection is Some(), mSelection->mHasRange is true, and mSelection->StartOffset() == mCaret->Offset()).
reported failure: "Assertion failure: false (Invalid ContentCache data)"
what the report's values imply: none given
what was invalid but not visible at the crash line: the internal invariant between mSelection and mCaret (checked inside ContentCache::IsValid()) was already broken when CacheCaret() called AssertIfInvalid().

## Where it should have been established
file: widget/ContentCache.cpp
function: mozilla::ContentCacheInChild::CacheCaret
line: 239-273 (guard inserted just after the MOZ_LOG call around original line 248)
why it fails: CacheCaret() can be invoked when mSelection exists but does not have a range (mSelection->mHasRange == false). In that case, there is no caret rect to query/cache, but the function continued on to the end and asserted overall cache validity. Ensuring the caret cache is explicitly treated as empty and returning early on the no-range path keeps the cache consistent.

## Explanation
The crash is triggered because AssertIfInvalid() is called unconditionally at the end of CacheCaret(), and AssertIfInvalid() crashes when IsValid() is false. IsValid() requires caret cache to be consistent with selection cache. When CacheCaret() is called while the selection has no range, we should not attempt to cache caret geometry; instead we should keep caret cache empty and return while the cache is still consistent.

## Patch summary
Add an early-return guard in ContentCacheInChild::CacheCaret() for the case where mSelection exists but mSelection->mHasRange is false, ensuring we don't proceed into a path that can leave the ContentCache in an invalid state when asserting invariants.

## Where the patch executes
It runs inside ContentCacheInChild::CacheCaret() immediately after the log statement and before any caret-rect querying or the final AssertIfInvalid() call; therefore it runs before the invariant check that currently fails.

## Why a fix at the crash site would not work
A fix in ContentCache::AssertIfInvalid() would only suppress the diagnostic assertion after the cache is already invalid; it would not restore the cache invariants nor prevent later consumers from observing inconsistent cached state.

## Plan history
The hypothesis did not change, but the patch location was corrected from CacheAll() to CacheCaret() after noticing the initial automated insertion landed in the wrong function.
