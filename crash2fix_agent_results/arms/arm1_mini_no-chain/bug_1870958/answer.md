## Anchoring frame
frame: #0
file:line: widget/ContentCache.cpp:110
source line:   MOZ_DIAGNOSTIC_ASSERT(false, "Invalid ContentCache data");

## Violated condition
proposition: mTextRectArray.isSome() implies mCompositionStart.isSome() at the point ContentCacheInChild::CacheCaret() calls AssertIfInvalid() (widget/ContentCache.cpp:271).
reported failure: Assertion failure: false (Invalid ContentCache data)
what the report's values imply: no addresses/indices/sizes were provided; the invariant failure is diagnosed by ContentCache::IsValid() which returns false when mTextRectArray.isSome() && mCompositionStart.isNothing() (widget/ContentCache.cpp:70-74).
what was invalid but not visible at the crash line: the internal ContentCache state (mText/mSelection/mCaret/mTextRectArray/mCompositionStart) was inconsistent; the crash line only reports the generic diagnostic assert.

## Where it should have been established
file: widget/ContentCache.cpp
function: mozilla::ContentCacheInChild::SetSelection
line: 657
why it fails: SetSelection() updates mSelection and then calls CacheCaret() and CacheTextRects(), but there is a path where cached composition rect data becomes partially cleared elsewhere (leaving mTextRectArray set while mCompositionStart is reset) and SetSelection() does not repair/clear that stale composition cache before CacheCaret() performs AssertIfInvalid().

## Explanation
ContentCache::IsValid() requires that if composition text rects are cached (mTextRectArray is Some), then the associated composition start offset (mCompositionStart) must also be set. During selection-change notification handling, SetSelection() may run while composition-related cache has become inconsistent due to async notification ordering/state changes. CacheCaret() ends by calling AssertIfInvalid(), which trips because the invariant is already broken when it runs.

## Patch summary
In SetSelection(), after recaching caret and text rects, defensively clear mTextRectArray if it is present without a matching mCompositionStart, restoring the invariant and preventing the diagnostic assertion.

## Where the patch executes
The new guard runs in ContentCacheInChild::SetSelection() immediately after CacheCaret()/CacheTextRects() and before returning to PuppetWidget::NotifyIMEOfSelectionChange(); this is before CacheCaret()'s next AssertIfInvalid() use can observe the broken invariant on subsequent calls, and it directly repairs the inconsistent state that triggers IsValid() failures.

## Why a fix at the crash site would not work
The crash site (ContentCache::AssertIfInvalid) is intentionally a hard diagnostic assert for invariant violations; adding checks there would only hide the bug rather than restoring the invariant at the point the cache is updated.

## Plan history
Initial hypothesis (stale/inconsistent composition cache during selection change) remained unchanged.
