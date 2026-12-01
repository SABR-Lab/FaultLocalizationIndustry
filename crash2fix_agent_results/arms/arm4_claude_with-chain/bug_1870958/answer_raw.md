## Anchoring frame
frame: #1
file:line: widget/ContentCache.cpp:271
source line:   AssertIfInvalid();

## Violated condition
proposition: In `ContentCacheInChild::CacheCaret`, after `mSelection` was set from the selection-change notification, `mSelection->IsValidIn(*mText)` was false. That is, `mSelection->mAnchor` or `mSelection->mFocus` was greater than `mText->Length()`. `ContentCache::IsValid()` requires every offset in `mSelection` to be within `mText`.
reported failure: Assertion failure: false (Invalid ContentCache data)
what the report's values imply: none given. The report has no ContentCache dump. The assert fires from CacheCaret on a path that came through SetSelection, so `mText` is Some and `mSelection` was just assigned.
what was invalid but not visible at the crash line: `mText` is stale relative to the new selection. The offsets in the notification's `SelectionChangeDataBase` are not checked against the cached `mText` length. The fault is in how `mSelection` was populated, not in CacheCaret.

## Where it should have been established
file: widget/ContentCache.cpp
function: ContentCacheInChild::SetSelection
line: 670
also touched: none
why it fails: `SetSelection` only checks `mText.isNothing()`. It then writes `mSelection = Some(Selection(aSelectionChangeData))` straight from the notification. It never checks that the offsets fit in the cached `mText`, which can be out of date. A text change may not have refreshed the cache, because `CacheText` can fail or the content can change between notifications. `CacheCaret` and `CacheTextRects` then run `AssertIfInvalid()` on the inconsistent state.

## Explanation
`PuppetWidget::NotifyIMEOfSelectionChange` assumes the text cache is already current. `SetSelection` copies the notification's selection into `mSelection` without checking it against `mText`. If the selection offsets exceed `mText->Length()`, `IsValid()` is already false. The next `CacheCaret` call hits `AssertIfInvalid()` and crashes the content process.

## Patch summary
In `SetSelection`, build the new selection first. If it does not fit in the cached `mText`, treat the text cache as stale and re-run `CacheText`, which re-queries text and selection together. Otherwise continue as before.

## Where the patch executes
It runs at the start of `SetSelection`, before `mSelection` is assigned and before `CacheCaret` and `CacheTextRects` run. At that point `mSelection` still holds its previous value, which was valid. No invalid state exists yet, so the change runs in time.

## Why a fix at the crash site would not work
`CacheCaret` is only the detector. It can't repair `mText` and `mSelection` from inside itself. Skipping the assert there would leave an inconsistent cache that is then sent to the parent process.

## Confidence
medium. I could not confirm how `mText` became stale relative to the selection, because the report has no ContentCache dump. The choice of `CacheText` as the recovery path is reasoned from the source, not tested.

## Edit
FILE: widget/ContentCache.cpp
<<<<<<< SEARCH
  mSelection = Some(Selection(aSelectionChangeData));

  if (mLastCommit.isSome()) {
=======
  Selection newSelection(aSelectionChangeData);
  if (MOZ_UNLIKELY(!newSelection.IsValidIn(*mText))) {
    // The cached text is stale for the new selection.  Re-cache the text, which
    // re-caches selection too, instead of storing an invalid selection.
    return CacheText(aWidget, nullptr);
  }

  mSelection = Some(std::move(newSelection));

  if (mLastCommit.isSome()) {
>>>>>>> REPLACE
