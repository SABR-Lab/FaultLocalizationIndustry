## Anchoring frame
frame: #0
file:line: dom/canvas/CanvasRenderingContext2D.cpp:433
source line:     if (mAllowOptimization) {

## Violated condition
proposition: In `AdjustedTarget::FillRect` (line 827), `mOptimizeFilter` was true while `mFilterTarget` was null, so the call at line 828 dereferenced a null `UniquePtr<AdjustedTargetForFilter>`. Frame #0 then read `mAllowOptimization` through that null `this`.
reported failure: crash in `AdjustedTargetForFilter::FillRect` at CanvasRenderingContext2D.cpp:433. The report gives no explicit reason; the "crash reason" it lists is a JS Interpreter line.
what the report's values imply: none given. The first member read on a null `this` faults, which matches the crash at line 433.
what was invalid but not visible at the crash line: the receiver, `AdjustedTarget::mFilterTarget`. It is null even though the flag `mOptimizeFilter` says it exists.

## Where it should have been established
file: dom/canvas/CanvasRenderingContext2D.cpp
function: AdjustedTarget::AdjustedTarget (constructor)
line: 766
also touched: none
why it fails: The constructor sets `mOptimizeFilter = true` at line 767, before it creates `mFilterTarget`. If `bounds.ToIntRect(&intBounds)` then fails (line 776), the constructor returns early and `mFilterTarget` is never created. The flag stays true while the pointer stays null. The `AdjustedTarget` wrapper methods (`FillRect`, `Stroke`, `StrokeLine`, `DrawSurface`) test `mOptimizeFilter` and then dereference `mFilterTarget`. That explains all the crash signatures.

## Explanation
With the filter optimization allowed and a filter applied, the constructor sets `mOptimizeFilter = true`. It then rounds the bounds and converts them to an int rect. When the bounds are huge or non-finite, `ToIntRect` fails and the constructor returns without creating `mFilterTarget`. The caller (`CanvasRenderingContext2D::FillRect`) still sees `UseOptimizeFilter()` as true and calls `target.FillRect`. That calls `mFilterTarget->FillRect` on a null pointer, and the crash is at the first member read.

## Patch summary
Move the `mOptimizeFilter = true` assignment to after the `ToIntRect` early return. The flag is then only true when `mFilterTarget` is about to be created. The constructor argument becomes a local value.

## Where the patch executes
It runs inside the `AdjustedTarget` constructor, before the early return at `ToIntRect` failure and before any draw call. The flag is never true on a path where `mFilterTarget` stays null, so every later `mOptimizeFilter` check sees a consistent state.

## Why a fix at the crash site would not work
The crash is a null receiver reached from `AdjustedTarget::FillRect`. A guard inside `AdjustedTargetForFilter::FillRect` would still run with `this == nullptr`. The same guard would also be needed in `Fill`, `Stroke`, `StrokeLine` and `DrawSurface`. The inconsistent flag is the cause, so the fix belongs where the flag is set.

## Confidence
medium. I did not check the callers' fallback behaviour for the `ToIntRect` failure path, where `mTarget` is the plain context target. I also did not confirm that this is the specific path that produced the crash.

## Edit
FILE: dom/canvas/CanvasRenderingContext2D.cpp
<<<<<<< SEARCH
      // Only allow optimizatoin of filters if no shadow is being drawn.
      if (aAllowOptimization && !mShadowTarget) {
        mOptimizeFilter = true;
      }

      bounds.RoundOut();

      if (!mTarget) {
        mTarget = aCtx->mTarget;
      }
      gfx::IntRect intBounds;
      if (!bounds.ToIntRect(&intBounds)) {
        return;
      }
      mFilterTarget = MakeUnique<AdjustedTargetForFilter>(
=======
      bounds.RoundOut();

      if (!mTarget) {
        mTarget = aCtx->mTarget;
      }
      gfx::IntRect intBounds;
      if (!bounds.ToIntRect(&intBounds)) {
        return;
      }

      // Only allow optimizatoin of filters if no shadow is being drawn.
      // This is set only once mFilterTarget is guaranteed to be created.
      if (aAllowOptimization && !mShadowTarget) {
        mOptimizeFilter = true;
      }

      mFilterTarget = MakeUnique<AdjustedTargetForFilter>(
>>>>>>> REPLACE
