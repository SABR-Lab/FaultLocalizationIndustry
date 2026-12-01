## Anchoring frame
frame: #0
file:line: dom/canvas/CanvasRenderingContext2D.cpp:433
source line:       RefPtr<Path> path = MakePathForRect(*mFinalTarget, aRect);

## Violated condition
proposition: In mozilla::dom::AdjustedTargetForFilter::FillRect, `mFinalTarget` is non-null at the point it is dereferenced as `*mFinalTarget`.
reported failure: not stated (report only shows "Crash reason: `) /js/src/vm/Interpreter.cpp:597:12`" which is incomplete/does not name the failing condition)
what the report's values imply: none given (no address/index/size values in the report)
what was invalid but not visible at the crash line: `mFinalTarget` was null (or otherwise invalid) even though the optimization path assumes it is a valid DrawTarget.

## Where it should have been established
file: dom/canvas/CanvasRenderingContext2D.cpp
function: mozilla::dom::AdjustedTarget::AdjustedTarget
line: 764-783
why it fails: AdjustedTarget can enable filter optimization (`mOptimizeFilter = true`) based only on `aAllowOptimization && !mShadowTarget`, and then passes `mTarget` as `aFinalTarget` into `AdjustedTargetForFilter`. If `mTarget` is null at that point, the optimized filter path later dereferences `mFinalTarget` (which is that null pointer) in `AdjustedTargetForFilter::FillRect`.

## Explanation
When filter optimization is enabled, `AdjustedTargetForFilter` records filter inputs directly onto the final draw target (`mFinalTarget`) instead of drawing into a temporary surface.
That optimized path unconditionally dereferences `mFinalTarget` to build a path (`MakePathForRect(*mFinalTarget, ...)`).
If `AdjustedTarget` constructs the filter helper with a null `mTarget`, `mFinalTarget` is null and the first optimized draw call (e.g. fillRect) crashes.

## Patch summary
Gate `mOptimizeFilter` on `mTarget` being non-null so we never enter the optimized filter-input path without a valid final DrawTarget.

## Where the patch executes
The new check runs inside `AdjustedTarget::AdjustedTarget`, before `AdjustedTargetForFilter` is constructed and before any optimized drawing methods can dereference `mFinalTarget`, so it executes while the condition (having a non-null final target) can still be enforced.

## Why a fix at the crash site would not work
A null-check in `AdjustedTargetForFilter::FillRect` would avoid this one dereference but would still leave the optimized filter machinery with no valid final DrawTarget to record to; the correct place to decide whether optimization is allowed is when the helper is created.

## Plan history
Hypothesis did not change.
