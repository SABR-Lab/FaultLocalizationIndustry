## Anchoring frame
frame: #1
file:line: gfx/2d/DrawTargetRecording.cpp:866
source line:     MOZ_CRASH(

## Violated condition
proposition: mFinalDT->CanCreateSimilarDrawTarget(aMaxSize, aFormat) is true when DrawTargetRecording::CreateSimilarDrawTargetForFilter is called in the content process.
reported failure: "Content-process DrawTargetRecording can't create requested clipped drawtarget"
what the report's values imply: none given
what was invalid but not visible at the crash line: the precondition that the underlying final DrawTarget (mFinalDT) supports creating a similar DrawTarget of size aMaxSize and format aFormat (here, A8) did not hold.

## Where it should have been established
file: widget/Theme.cpp
function: Theme::PaintCircleShadow
line: 606
why it fails: PaintCircleShadow calls aDrawTarget.CreateSimilarDrawTargetForFilter(dtSize, SurfaceFormat::A8, ...) without checking aDrawTarget.CanCreateSimilarDrawTarget(dtSize, SurfaceFormat::A8). When aDrawTarget is a DrawTargetRecording in a content process and the underlying mFinalDT cannot create that similar target, DrawTargetRecording intentionally MOZ_CRASHes instead of returning nullptr.

## Explanation
Theme::PaintCircleShadow computes dtSize from the box size and then requests an A8 offscreen DrawTarget via CreateSimilarDrawTargetForFilter.
On some platforms / backends, the underlying draw target cannot create an A8 similar target of that size, so DrawTargetRecording::CreateSimilarDrawTargetForFilter takes its content-process crash path.
Other code in gfx (e.g. DrawTarget::DrawShadow / ResolveFilterInput) guards similar allocations with CanCreateSimilarDrawTarget; this call site did not.

## Patch summary
Add a CanCreateSimilarDrawTarget(dtSize, SurfaceFormat::A8) early-return guard in Theme::PaintCircleShadow before calling CreateSimilarDrawTargetForFilter.

## Where the patch executes
The new guard runs in Theme::PaintCircleShadow immediately before the crashing call into DrawTargetRecording::CreateSimilarDrawTargetForFilter, while the decision to attempt allocation is still being made, so it prevents entering the MOZ_CRASH path.

## Why a fix at the crash site would not work
Changing DrawTargetRecording::CreateSimilarDrawTargetForFilter to not crash would defeat its purpose (finding bad call sites) and would mask other incorrect callers; the correct fix is to avoid making unsupported similar-drawtarget requests from callers.

## Plan history
Hypothesis unchanged.
