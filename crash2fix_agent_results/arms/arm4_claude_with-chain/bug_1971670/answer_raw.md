FILE: dom/base/TextDirectiveCreator.cpp
<<<<<<< SEARCH
          aRange->EndRef());
  endPoint =
      TextDirectiveUtil::FindWordBoundary<TextScanDirection::Right>(endPoint);
=======
          aRange->EndRef());
  // If the range only contains whitespace, skipping whitespace moves the start
  // point past the end point (and the end point before the start point).
  if (const auto whitespaceCmp =
          nsContentUtils::ComparePoints(startPoint, endPoint);
      whitespaceCmp && *whitespaceCmp == 1) {
    TEXT_FRAGMENT_LOG("Range does not contain non-whitespace text.");
    return Result<RefPtr<AbstractRange>, ErrorResult>(nullptr);
  }
  endPoint =
      TextDirectiveUtil::FindWordBoundary<TextScanDirection::Right>(endPoint);
>>>>>>> REPLACE

Wait — that block is wrong: it checks before the start point's word-boundary step runs. I need to give the final answer in the required format, so here it is.

## Anchoring frame
frame: #0
file:line: dom/base/TextDirectiveCreator.cpp:113
source line:               u"<Could not be converted to string>"_ns)));

## Violated condition
proposition: In `ExtendRangeToWordBoundaries`, `startPoint` is not after `endPoint`. The `MOZ_DIAGNOSTIC_ASSERT` at lines 126-129 checks this condition, and it was false when the assert ran.
reported failure: MOZ_DIAGNOSTIC_ASSERT(cmp && *cmp != 1) (The new end point must not be before the start point.)
what the report's values imply: `ComparePoints(startPoint, endPoint)` returned 1, so the start is after the end. The input range was not collapsed. Its content was non-empty, but it was probably whitespace only.
what was invalid but not visible at the crash line: The input range's content is non-empty but contains no non-whitespace text. `FindNextNonWhitespacePosition<Right>` on the start and `FindNextNonWhitespacePosition<Left>` on the end move the two points past each other. The reported line 113 is only the nearest statement the optimized build attributed the frame to.

## Where it should have been established
file: dom/base/TextDirectiveCreator.cpp
function: TextDirectiveCreator::ExtendRangeToWordBoundaries
line: 120
also touched: none
why it fails: `CreateTextDirectiveFromRange` only rejects empty content (line 43). A range containing only whitespace passes that check and then reaches the whitespace-skipping step. That step can leave `startPoint` after `endPoint`, and nothing re-checks the order before the assert.

## Explanation
The selection range has non-empty content that is all whitespace, so it passes the `IsEmpty()` check. `startPoint` is moved right past the whitespace and `endPoint` is moved left past it. The two points now cross. The word-boundary steps do not repair this, so the assert at line 127 fires. The order has to be checked right after the two whitespace skips.

## Patch summary
After both whitespace-skipping steps, return a null range, which means "nothing to create", if `startPoint` is after `endPoint`. The caller already handles a null result.

## Where the patch executes
The check runs after both `FindNextNonWhitespacePosition` calls, where the points first cross, and before the diagnostic assert. It therefore runs in time. As written above, the block is not correct, because it sits between the end point's skip and word-boundary calls, and the start point's `FindWordBoundary` call comes before it. The block below fixes that by anchoring on the start point's word-boundary call.

## Why a fix at the crash site would not work
A fix at the assert would only turn a crash into a wrong result. The cause is the whitespace-only range, so the check belongs where the points are computed.

## Confidence
medium. I did not build or run anything. The whitespace-only trigger is inferred from the source, not confirmed against a reproduction. The patch below also hasn't been checked against the exact file text beyond the lines I read.

## Edit
FILE: dom/base/TextDirectiveCreator.cpp
<<<<<<< SEARCH
  startPoint =
      TextDirectiveUtil::FindWordBoundary<TextScanDirection::Left>(startPoint);

  RangeBoundary endPoint =
      TextDirectiveUtil::FindNextNonWhitespacePosition<TextScanDirection::Left>(
          aRange->EndRef());
=======
  RangeBoundary endPoint =
      TextDirectiveUtil::FindNextNonWhitespacePosition<TextScanDirection::Left>(
          aRange->EndRef());
  // If the range only contains whitespace, skipping whitespace moves the start
  // point past the end point.
  if (const auto whitespaceCmp =
          nsContentUtils::ComparePoints(startPoint, endPoint);
      whitespaceCmp && *whitespaceCmp == 1) {
    TEXT_FRAGMENT_LOG("Range does not contain non-whitespace text.");
    return Result<RefPtr<AbstractRange>, ErrorResult>(nullptr);
  }
  startPoint =
      TextDirectiveUtil::FindWordBoundary<TextScanDirection::Left>(startPoint);
>>>>>>> REPLACE
