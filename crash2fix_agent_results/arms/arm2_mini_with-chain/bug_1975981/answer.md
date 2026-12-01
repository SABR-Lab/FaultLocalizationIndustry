## Anchoring frame
frame: #0
file:line: dom/canvas/CanvasRenderingContext2D.cpp:433
source line:     if (mAllowOptimization) {

## Violated condition
proposition: in mozilla::dom::AdjustedTargetForFilter::FillRect(), mFinalTarget is non-null (and usable) when mAllowOptimization is true and the code evaluates `MakePathForRect(*mFinalTarget, aRect)`.
reported failure: not stated (crash report shows only `) /js/src/vm/Interpreter.cpp:597:12` as crash reason)
what the report's values imply: none given
what was invalid but not visible at the crash line: mFinalTarget was null (or otherwise unusable), which is later dereferenced as `*mFinalTarget` inside the mAllowOptimization branch.

## Where it should have been established
file: dom/canvas/CanvasRenderingContext2D.cpp
function: mozilla::dom::AdjustedTargetForFilter::AdjustedTargetForFilter
line: 388 (the early-return optimization branch)
why it fails: when aAllowOptimization/mAllowOptimization is true, the constructor immediately returns without setting mTarget and without validating mFinalTarget; later drawing operations in the same mode dereference mFinalTarget.

## Explanation
AdjustedTarget creates an AdjustedTargetForFilter with `aFinalTarget` set to the current `mTarget` and enables the optimization mode in some cases.
In that mode the AdjustedTargetForFilter constructor returned early, leaving it with a potentially-null mFinalTarget and no fallback initialization.
When CanvasRenderingContext2D::FillRect calls through AdjustedTarget into AdjustedTargetForFilter::FillRect, the optimization branch dereferences `*mFinalTarget` to build a path and defer filter input.
If mFinalTarget was null/invalid, this produces the crash.

## Patch summary
In the optimization-mode constructor path, validate `mFinalTarget` and initialize `mTarget` to `mFinalTarget` so DT() is always a sane passthrough and later optimization drawing code never dereferences a null target.

## Where the patch executes
The added validation/initialization runs in AdjustedTargetForFilter::AdjustedTargetForFilter() at construction time, before any calls to AdjustedTargetForFilter::FillRect/Stroke/etc can occur, so it runs while the invariant (whether a usable final target exists) can still be enforced.

## Why a fix at the crash site would not work
A guard inside FillRect would still leave other optimized operations (StrokeLine, DrawSurface, etc.) able to crash the same way, and it would paper over the fact that the RAII object was constructed in an invalid state. Establishing the invariant in the constructor prevents all such callsites.

## Plan history
Hypothesis did not change.
