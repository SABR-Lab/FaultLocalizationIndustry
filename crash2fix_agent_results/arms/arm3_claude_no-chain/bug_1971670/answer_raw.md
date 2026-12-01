## Anchoring frame
frame: #0
file:line: dom/base/TextDirectiveCreator.cpp:113
source line:           TextDirectiveUtil::RangeContentAsString(aRange).unwrapOr(

(The frame is attributed to the logging line. The statement that can execute and actually fails is the `MOZ_DIAGNOSTIC_ASSERT(cmp && *cmp != 1, ...)` at lines 127-129, in `ExtendRangeToWordBoundaries`.)

## Violated condition
proposition: In `ExtendRangeToWordBoundaries`, after `startPoint` is moved right past whitespace and then to a word boundary, and `endPoint` is moved left past whitespace and then to a word boundary, `startPoint` is not after `endPoint`. This was false.
reported failure: `MOZ_DIAGNOSTIC_ASSERT(cmp && *cmp != 1) (The new end point must not be before the start point.)`
what the report's values imply: Either `ComparePoints` returned Nothing (a boundary is invalid or in a different tree) or it returned 1 (start is after end). The code does not guarantee the start and end remain ordered. The input range is non-collapsed and has non-empty text, so it can consist only of whitespace or a short span near a word edge. Skipping whitespace forward from the start and backward from the end then crosses the two points.
what was invalid but not visible at the crash line: The ordering of the two independently computed boundaries. Each is derived from a different end of `aRange`, and nothing ties them together. The assert is the only check of this, and it compiles out in release builds.

## Where it should have been established
file: dom/base/TextDirectiveCreator.cpp
function: TextDirectiveCreator::ExtendRangeToWordBoundaries
line: 125
also touched: none
why it fails: The function handles "extension collapsed the range" by returning nullptr, which the caller turns into `VoidCString()`. It only handles the case where the two boundaries are equal or the range is empty. It does not handle the case where the boundaries are inverted, or not comparable. In that case it asserts, and in release builds it passes the inverted points to `StaticRange::Create`.

## Explanation
`CreateTextDirectiveFromRange` checks that the input range has non-empty text, but that text may be all whitespace. `ExtendRangeToWordBoundaries` then moves the start rightward past whitespace and the end leftward past whitespace. Those moves can cross, so the start ends up after the end. The diagnostic assert fires on exactly this state. The existing "collapsed" fallback was meant to cover degenerate extension results, and inverted or incomparable boundaries should take that same path.

## Patch summary
Replace the diagnostic-only assert with a runtime check. If the points are invalid, not comparable, or the start is after the end, treat the result as a collapsed range and return nullptr, so no text directive is created.

## Where the patch executes
It runs in `ExtendRangeToWordBoundaries` immediately after `startPoint` and `endPoint` are computed. That is the first point at which the ordering is known to be false, and it is before the `StaticRange::Create` call and before any consumer sees the points. It therefore runs in time.

## Why a fix at the crash site would not work
The crash site is this check itself, so the fix does go there. The check is turned from an assert into a graceful early return, which is what the existing collapsed-range path already does.

## Confidence
medium. I did not read `TextDirectiveUtil::FindNextNonWhitespacePosition` or `FindWordBoundary`, so I do not know which exact input produces the inverted points. The all-whitespace or adjacent-boundary case is inferred. Returning nullptr is safe for either cause, because the caller already handles it.

## Edit
FILE: dom/base/TextDirectiveCreator.cpp
<<<<<<< SEARCH
#if MOZ_DIAGNOSTIC_ASSERT_ENABLED
  auto cmp = nsContentUtils::ComparePoints(startPoint, endPoint);
  MOZ_DIAGNOSTIC_ASSERT(
      cmp && *cmp != 1,
      "The new end point must not be before the start point.");
#endif

  if (startPoint.IsSetAndValid() && endPoint.IsSetAndValid()) {
=======
  if (startPoint.IsSetAndValid() && endPoint.IsSetAndValid()) {
    const auto cmp = nsContentUtils::ComparePoints(startPoint, endPoint);
    if (!cmp || *cmp == 1) {
      TEXT_FRAGMENT_LOG(
          "Extending to word boundaries resulted in an invalid range.");
      return Result<RefPtr<AbstractRange>, ErrorResult>(nullptr);
    }
>>>>>>> REPLACE
