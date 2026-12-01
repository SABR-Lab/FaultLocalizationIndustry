## Anchoring frame
frame: #0
file:line: dom/canvas/CanvasRenderingContext2D.cpp:433
source line:     if (mAllowOptimization) {

## Violated condition
proposition: When `AdjustedTarget::FillRect` runs with `mOptimizeFilter == true`, `mFilterTarget` is non-null. In the crash it was null, so `mFilterTarget->FillRect(...)` ran on a null `AdjustedTargetForFilter`. `this` was null, and the first member read, `mAllowOptimization`, faulted.
reported failure: Crash [@ mozilla::dom::AdjustedTargetForFilter::FillRect]; the frame is attributed to line 433, the first member read
what the report's values imply: the receiver of frame #0 was null or invalid. Frame #1 (line 828) is the call `mFilterTarget->FillRect(...)`.
what was invalid but not visible at the crash line: `AdjustedTarget::mFilterTarget`, a UniquePtr in the caller's object. The crashing function never mentions it.

## Where it should have been established
file: dom/canvas/CanvasRenderingContext2D.cpp
function: AdjustedTarget::AdjustedTarget (constructor)
line: 766
also touched: none
why it fails: The constructor sets `mOptimizeFilter = true` at line 767, before `mFilterTarget` exists. Then `if (!bounds.ToIntRect(&intBounds)) { return; }` at line 776 returns early. `mFilterTarget` stays null while `mOptimizeFilter` stays true. Fill, FillRect, Stroke, StrokeLine and DrawSurface all test `mOptimizeFilter` and dereference `mFilterTarget`, which matches the signature list.

## Explanation
`mOptimizeFilter` means "a filter target exists and defers the draw input". The constructor sets it before it knows the filter target will be created. When `bounds.ToIntRect` fails (for example with huge or non-finite bounds), the constructor returns without creating `mFilterTarget`. `CanvasRenderingContext2D::FillRect` then calls `AdjustedTarget::FillRect`. That sees `mOptimizeFilter` true and calls through the null `mFilterTarget`, which crashes in `AdjustedTargetForFilter::FillRect`.

## Patch summary
Clear `mOptimizeFilter` on the `ToIntRect` early-return path, so the flag is true only when `mFilterTarget` is created. The draw then falls back to the normal `mTarget` path.

## Where the patch executes
It runs inside the constructor, on the early-return path where `mOptimizeFilter` has just been set true and `mFilterTarget` is about to be left null. That is before any `FillRect`, `Stroke` or other draw call on the object, so it runs in time.

## Why a fix at the crash site would not work
The crash is a call through a null `this`, so a check inside `AdjustedTargetForFilter::FillRect` would run only after the null dereference had already happened. The flag and pointer must be made consistent in the `AdjustedTarget` constructor. Guarding each of the five wrappers would only treat the symptom.

## Confidence
medium. Setting `mOptimizeFilter` ahead of the `ToIntRect` early return is the only path I found that leaves it true with `mFilterTarget` null. I did not check whether other callers read `UseOptimizeFilter()` after such a failed construction. Those callers would also see the corrected flag.

## Edit
FILE: dom/canvas/CanvasRenderingContext2D.cpp
<<<<<<< SEARCH
      if (!bounds.ToIntRect(&intBounds)) {
        return;
      }
      mFilterTarget = MakeUnique<AdjustedTargetForFilter>(
=======
      if (!bounds.ToIntRect(&intBounds)) {
        mOptimizeFilter = false;
        return;
      }
      mFilterTarget = MakeUnique<AdjustedTargetForFilter>(
>>>>>>> REPLACE
