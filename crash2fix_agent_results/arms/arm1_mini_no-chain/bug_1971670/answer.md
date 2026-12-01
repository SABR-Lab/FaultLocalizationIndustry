## Anchoring frame
frame: #0
file:line: dom/base/TextDirectiveCreator.cpp:113
source line:               u"<Could not be converted to string>"_ns)));

## Violated condition
proposition: In TextDirectiveCreator::ExtendRangeToWordBoundaries, nsContentUtils::ComparePoints(startPoint, endPoint) must not report that endPoint is before startPoint (i.e. the returned comparison value must not be 1) at the MOZ_DIAGNOSTIC_ASSERT.
reported failure: MOZ_DIAGNOSTIC_ASSERT(cmp && *cmp != 1) (The new end point must not be before the start point.)
what the report's values imply: none given
what was invalid but not visible at the crash line: endPoint was ordered before startPoint after independently extending both ends to non-whitespace and word boundaries.

## Where it should have been established
file: dom/base/TextDirectiveCreator.cpp
function: mozilla::dom::TextDirectiveCreator::ExtendRangeToWordBoundaries
line: 115-124
why it fails: startPoint is moved rightwards (skip whitespace then extend left to word boundary) while endPoint is moved leftwards (skip whitespace then extend right to word boundary); for some inputs these adjustments can cross, producing an inverted range, but the code asserted instead of handling that case.

## Explanation
CreateTextDirectiveFromRange calls ExtendRangeToWordBoundaries on a non-collapsed selection range.
ExtendRangeToWordBoundaries computes new boundaries by skipping whitespace and snapping to word boundaries at each end.
For certain selections (notably ones with little/no real text after trimming), these operations can move the endpoints past each other.
The diagnostic assert treated that as impossible and crashed before the later logic that already handles the “collapsed/invalid range” outcome by returning null.

## Patch summary
Keep the diagnostic check that ComparePoints succeeds, but stop asserting that the computed end cannot be before the start.
When the computed endpoints are inverted, return nullptr (same behavior family as the existing collapsed-range handling) instead of crashing.

## Where the patch executes
The new check runs immediately after computing startPoint/endPoint and before calling StaticRange::Create(startPoint, endPoint), i.e. before the invalid inverted range would be used.

## Why a fix at the crash site would not work
A fix that only changes the MOZ_DIAGNOSTIC_ASSERT message or disables it would still leave StaticRange::Create receiving an inverted range on the same inputs; the right fix is to handle the inverted-endpoints case before constructing the new range.

## Plan history
Initial hypothesis (endpoint adjustment can invert the range) stayed the same.
