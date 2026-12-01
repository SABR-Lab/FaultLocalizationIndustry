## Anchoring frame
frame: #2
file:line: widget/Theme.cpp:606
source line:   RefPtr<DrawTarget> ellipseDT = aDrawTarget.CreateSimilarDrawTargetForFilter(

## Violated condition
proposition: In Theme::PaintCircleShadow, `aDrawTarget.CanCreateSimilarDrawTarget(dtSize, SurfaceFormat::A8)` was false when `CreateSimilarDrawTargetForFilter(dtSize, A8, ...)` was called. In a content process, DrawTargetRecording turns that case into MOZ_CRASH instead of returning null.
reported failure: MOZ_CRASH(Content-process DrawTargetRecording can't create requested clipped drawtarget)
what the report's values imply: The `else if (XRE_IsContentProcess())` branch in DrawTargetRecording.cpp:864 ran. So `mFinalDT->CanCreateSimilarDrawTarget(aMaxSize, aFormat)` returned false, which most likely means dtSize, taken from the slider thumb's rounded box size, was too large for the backend.
what was invalid but not visible at the crash line: The size `dtSize` (rounded from `aBoxRect.Size()`) was never checked for creatability. Only `IsEmpty()` was checked, and the caller already handles a null return.

## Where it should have been established
file: widget/Theme.cpp
function: Theme::PaintCircleShadow
line: 606
also touched: none
why it fails: The function checks only `dtSize.IsEmpty()` and assumes a null return covers every failure. DrawTargetRecording does not return null in content processes when the size can't be created. It crashes. Nothing before the call checks that the size is creatable.

## Explanation
PaintRange paints the slider thumb and calls PaintCircleShadow with a box rect that is not bounded in size, for example under extreme zoom or an oversized range input. PaintCircleShadow rounds that size to `dtSize` and asks the recording draw target for a similar A8 draw target. The underlying draw target refuses the size, and the content-process branch calls MOZ_CRASH. The caller already treats a null `ellipseDT` as "skip the shadow", so it only needs to ask `CanCreateSimilarDrawTarget` first.

## Patch summary
Return early from PaintCircleShadow when `aDrawTarget.CanCreateSimilarDrawTarget(dtSize, SurfaceFormat::A8)` is false. The shadow is then skipped, as it already is for the empty-size and null cases.

## Where the patch executes
The check runs immediately before `CreateSimilarDrawTargetForFilter`, in the same function. It uses the same predicate that makes DrawTargetRecording crash, so it runs while the crash is still avoidable.

## Why a fix at the crash site would not work
A fix inside CreateSimilarDrawTargetForFilter would have to change the deliberate content-process crash, whose comment says to see CreateSimilarDrawTarget. The caller is the one that can handle failure by skipping the optional shadow.

## Confidence
medium. I did not read `CanCreateSimilarDrawTarget` or `PaintRange` to confirm the rect is oversized, so the cause of the failing size is inferred. The guard is correct whatever the reason it fails.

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
