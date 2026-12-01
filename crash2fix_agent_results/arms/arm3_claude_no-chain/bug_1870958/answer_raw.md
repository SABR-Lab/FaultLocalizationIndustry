Status: I've finished reading the source and am writing up the result.

## Anchoring frame
frame: #1
file:line: widget/ContentCache.cpp:271
source line:   AssertIfInvalid();

## Violated condition
proposition: In `ContentCacheInChild::CacheCaret`, at the `AssertIfInvalid()` call, `ContentCache::IsValid()` was false. The most likely reason is that `mSelection`, set from the notification's selection data, has `mAnchor` or `mFocus` greater than `mText->Length()`. That would make `mSelection->IsValidIn(*mText)` false.
reported failure: "Assertion failure: false (Invalid ContentCache data)"
what the report's values imply: none given. The ContentCache dump goes to app notes and is not in the report. Other `IsValid()` clauses could also have failed, but this one is the only one `SetSelection` can break. `CacheCaret` itself sets `mCaret` from `mSelection->StartOffset()`, and `mTextRectArray` is not touched on this path before the assert.
what was invalid but not visible at the crash line: `mText` is stale. It was cached before the content changed, while the selection offsets in the notification come from the current content. `CacheCaret` never reads `mText`.

## Where it should have been established
file: widget/ContentCache.cpp
function: ContentCacheInChild::SetSelection
line: 670
also touched: none
why it fails: `SetSelection` assumes a text-change notification always arrives first and has already refreshed `mText`. It then stores `Selection(aSelectionChangeData)` straight into `mSelection` without checking it against `mText`. When the cached text is shorter than the selection offsets, `mSelection` is invalid for `mText`. `CacheCaret` then asserts, and so does `CacheTextRects`. Nothing on this path re-synchronizes the text.

## Explanation
`PuppetWidget::NotifyIMEOfSelectionChange` calls `SetSelection` and relies on the text cache already matching the content. If it does not, `SetSelection` overwrites `mSelection` with offsets beyond `mText->Length()`. `CacheCaret` runs next and calls `AssertIfInvalid()`, which sees `mSelection` invalid in `mText` and crashes. The check that should have happened is in `SetSelection`, before any caching that asserts on validity.

## Patch summary
In `SetSelection`, after storing the new selection, check `IsValidIn(*mText)`. If it fails, the text is stale, so call `CacheText`, which re-queries the text and then the selection, caret and rects, and return its result.

## Where the patch executes
It runs inside `SetSelection`, immediately after `mSelection` is assigned and before `CacheCaret`. This is before the first `AssertIfInvalid()` that can see the invalid state, so it runs in time. `CacheText` resets and re-queries `mSelection` and `mCaret` consistently with the freshly fetched text.

## Why a fix at the crash site would not work
`CacheCaret` and `AssertIfInvalid` only see the already-inconsistent `mSelection` and `mText`. The text can only be refreshed earlier, in `SetSelection`, and guarding the assert would only hide the stale cache.

## Confidence
medium. I could not see the ContentCache dump, so the exact failing clause of `IsValid()` is inferred. A stale `mText` with an out-of-range selection is the only clause `SetSelection` can break. I also did not confirm that `CacheText` has a default for its `aNotification` argument. The existing `CacheCaret(aWidget)` call suggests a default exists for that function, but I did not read `CacheText`'s declaration, so the patch passes `nullptr` explicitly.

## Edit
FILE: widget/ContentCache.cpp
<<<<<<< SEARCH
  mSelection = Some(Selection(aSelectionChangeData));

  if (mLastCommit.isSome()) {
    // Forget last commit string range if selection is not collapsed
=======
  mSelection = Some(Selection(aSelectionChangeData));

  // If the selection is outside the cached text, the cached text is stale.
  // Re-query the text (which also re-queries selection, caret and rects) so
  // that the cache is consistent.
  if (MOZ_UNLIKELY(!mSelection->IsValidIn(*mText))) {
    return CacheText(aWidget, nullptr);
  }

  if (mLastCommit.isSome()) {
    // Forget last commit string range if selection is not collapsed
>>>>>>> REPLACE
