## Anchoring frame
frame: #1
file:line: gfx/2d/DrawTargetRecording.cpp:866
source line:     MOZ_CRASH(

## Violated condition
proposition: mFinalDT->CanCreateSimilarDrawTarget(aMaxSize, aFormat) is true when DrawTargetRecording::CreateSimilarDrawTargetForFilter is called in the content process.
reported failure: "Content-process DrawTargetRecording can't create requested clipped drawtarget"
what the report's values imply: no size/limit values were reported; the crash indicates CanCreateSimilarDrawTarget(aMaxSize, aFormat) returned false in a content process.
what was invalid but not visible at the crash line: aMaxSize (derived from widget geometry) exceeded the backend's ability/limits to allocate an A8 similar draw target on mFinalDT.

## Where it should have been established
file: widget/Theme.cpp
function: mozilla::widget::Theme::PaintCircleShadow
line: 606
why it fails: PaintCircleShadow calls aDrawTarget.CreateSimilarDrawTargetForFilter(dtSize, SurfaceFormat::A8, ...) without first checking aDrawTarget.CanCreateSimilarDrawTarget(dtSize, SurfaceFormat::A8), so a DrawTargetRecording in content can hit its deliberate MOZ_CRASH path when the backend refuses that allocation.

## Explanation
Theme::PaintCircleShadow builds a blur filter and then allocates an offscreen A8 draw target sized to the control's box. When the drawing backend is a DrawTargetRecording in a content process, CreateSimilarDrawTargetForFilter will MOZ_CRASH if the underlying mFinalDT reports it cannot create that size/format. For oversized widget rectangles (e.g. extreme zoom/geometry), that predicate can be false, turning a missing-shadow scenario into a content-process crash.

## Patch summary
Add a CanCreateSimilarDrawTarget(dtSize, SurfaceFormat::A8) guard in Theme::PaintCircleShadow and bail out (skip the shadow) when the backend cannot allocate the requested offscreen surface.

## Where the patch executes
The new guard runs in Theme::PaintCircleShadow immediately before calling CreateSimilarDrawTargetForFilter, i.e. before the condition becomes false at the crash point, so it prevents reaching DrawTargetRecording's MOZ_CRASH path.

## Why a fix at the crash site would not work
A guard inside DrawTargetRecording::CreateSimilarDrawTargetForFilter would still be after the allocation capability check has already failed; changing it to not-crash would defeat the existing "root out bad callers" intent. The correct fix is to avoid making an un-creatable request in the first place.

## Plan history
Hypothesis unchanged.
