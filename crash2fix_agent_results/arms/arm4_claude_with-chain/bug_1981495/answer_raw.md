## Anchoring frame
frame: #2
file:line: widget/Theme.cpp:606
source line:   RefPtr<DrawTarget> ellipseDT = aDrawTarget.CreateSimilarDrawTargetForFilter(

## Violated condition
proposition: In `Theme::PaintCircleShadow`, `aDrawTarget.CanCreateSimilarDrawTarget(dtSize, SurfaceFormat::A8)` was false at the call to `CreateSimilarDrawTargetForFilter`. `dtSize` comes from the thumb rect and can be too large for the backend to allocate. The callee's `mFinalDT->CanCreateSimilarDrawTarget(aMaxSize, aFormat)` check therefore failed, and in a content process that failure is a deliberate MOZ_CRASH.
reported failure: "Hit MOZ_CRASH(Content-process DrawTargetRecording can't create requested clipped drawtarget)"
what the report's values imply: The frame #1 branch is the one taken when the final DT cannot create a similar target of that size and format. The recording DT crashes content processes on purpose to "root out bad callers". Frame #1 itself is only the MOZ_CRASH; the real logic is the caller's missing check.
what was invalid but not visible at the crash line: `dtSize` is only checked for emptiness (`dtSize.IsEmpty()` at line 603). It is never checked for being creatable. The caller already handles a null result at line 609, but that never runs in a content process because the callee crashes first.

## Where it should have been established
file: widget/Theme.cpp
function: Theme::PaintCircleShadow
line: 603
also touched: none
why it fails: The only guard before the call is `dtSize.IsEmpty()`. The function never asks `aDrawTarget.CanCreateSimilarDrawTarget`, which is the documented way for a caller to avoid the crash in `CreateSimilarDrawTarget` and `CreateSimilarDrawTargetForFilter`. When the thumb rect is large, for example at an extreme zoom or DPI ratio, the call proceeds anyway.

## Explanation
`PaintRange` calls `PaintCircleShadow` for the slider thumb. `PaintCircleShadow` computes `dtSize` from the box rect and checks only that it is non-empty. It then calls `CreateSimilarDrawTargetForFilter` on a recording DT. The final DT cannot create a target of that size, so the recording DT takes the content-process MOZ_CRASH path instead of returning null. The caller's existing null check was meant to handle this case but is never reached.

## Patch summary
Return early from `PaintCircleShadow`, skipping the shadow, when `aDrawTarget.CanCreateSimilarDrawTarget(dtSize, SurfaceFormat::A8)` is false. The check is added to the existing empty-size guard.

## Where the patch executes
The check runs in `PaintCircleShadow` before the `CreateSimilarDrawTargetForFilter` call. At that point nothing has been recorded or allocated yet. It runs before the callee's crash branch, so it is in time.

## Why a fix at the crash site would not work
The crash site is a deliberate MOZ_CRASH. Turning it into a null return would remove the check that finds bad callers. The caller is the one that should avoid asking for an impossible size, and it already handles the null case.

## Confidence
medium. I did not check which size or zoom triggers the failure, nor what `CanCreateSimilarDrawTarget` does for the Skia or Cairo backends, so I can't confirm the size is the cause. I did not check whether other callers of this API have the same gap.

## Edit
FILE: widget/Theme.cpp
<<<<<<< SEARCH
  if (dtSize.IsEmpty()) {
    return;
  }
  RefPtr<DrawTarget> ellipseDT = aDrawTarget.CreateSimilarDrawTargetForFilter(
=======
  if (dtSize.IsEmpty() ||
      !aDrawTarget.CanCreateSimilarDrawTarget(dtSize, SurfaceFormat::A8)) {
    return;
  }
  RefPtr<DrawTarget> ellipseDT = aDrawTarget.CreateSimilarDrawTargetForFilter(
>>>>>>> REPLACE
