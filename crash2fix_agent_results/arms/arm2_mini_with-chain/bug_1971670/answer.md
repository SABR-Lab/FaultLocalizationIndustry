## Anchoring frame
frame: #0
file:line: dom/base/TextDirectiveCreator.cpp:113
source line:               u"<Could not be converted to string>"_ns)));

## Violated condition
proposition: In TextDirectiveCreator::ExtendRangeToWordBoundaries, after computing `startPoint` and `endPoint`, `nsContentUtils::ComparePoints(startPoint, endPoint)` must return a value and that value must not be `1` (i.e. the new end point must not be before the new start point).
reported failure: `MOZ_DIAGNOSTIC_ASSERT(cmp && *cmp != 1) (The new end point must not be before the start point.)`
what the report's values imply: No addresses/indices/sizes were reported; the diagnostic assert implies either `cmp` was `Nothing` (points not comparable) or `*cmp == 1` (endPoint ordered before startPoint).
what was invalid but not visible at the crash line: The invalid state is the relative ordering/comparability of `startPoint` vs `endPoint`, which is computed later in the function; the attributed crash line (a logging call) is not where the violated condition is checked.

## Where it should have been established
file: dom/base/TextDirectiveCreator.cpp
function: mozilla::dom::TextDirectiveCreator::ExtendRangeToWordBoundaries
line: 115
why it fails: The endpoint expansion via `TextDirectiveUtil::FindNextNonWhitespacePosition` and `TextDirectiveUtil::FindWordBoundary` can return boundaries that are not comparable or whose ordering is reversed (end before start) for some DOM/range configurations; the code only asserts this invariant instead of handling it.

## Explanation
ExtendRangeToWordBoundaries computes new word-boundary-aligned `startPoint` and `endPoint` from the input range. In some cases those computed points are not comparable, or the computed end winds up preceding the computed start. In diagnostic builds this violates the asserted invariant and triggers the MOZ_DIAGNOSTIC_ASSERT crash. The caller already treats a null return as "cannot create a directive", so safely bailing out is consistent with existing error-handling.

## Patch summary
Add a non-diagnostic guard that checks `ComparePoints(startPoint, endPoint)` after computing both points and returns `nullptr` (no directive) if the points are not comparable or the end precedes the start.

## Where the patch executes
The new guard runs inside ExtendRangeToWordBoundaries immediately after `startPoint`/`endPoint` are computed and before `StaticRange::Create(startPoint, endPoint, rv)`, i.e. before the invalid ordering would be used and while both points are still available to validate.

## Why a fix at the crash site would not work
The reported crash line is a logging statement; changing it cannot affect the later assertion about start/end ordering. The fix must run after both endpoints are computed but before they are consumed.

## Plan history
Hypothesis did not change.
