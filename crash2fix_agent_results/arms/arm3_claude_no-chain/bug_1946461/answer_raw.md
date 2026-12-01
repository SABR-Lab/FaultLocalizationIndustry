## Anchoring frame
frame: #0
file:line: dom/events/Event.cpp:750
source line:   MOZ_ASSERT(aPresContext->PresShell()->GetRootFrame());

(The reported frame is `PresShell::GetRootFrame` at PresShell.h:431. It is a single-return accessor, so the real logic frame is its caller, `Event::GetOffsetCoords`. The report's line 720 does not match this checkout. The unguarded `GetRootFrame()` call is at line 756 in this tree.)

## Violated condition
proposition: In `Event::GetOffsetCoords`, `aPresContext->PresShell()` is a live PresShell whose `mFrameConstructor` is non-null at the time `GetRootFrame()` is called on line 756. It was not.
reported failure: EXCEPTION_ACCESS_VIOLATION_READ in `UniquePtr<nsCSSFrameConstructor>::operator->`
what the report's values imply: The read went through a null `mFrameConstructor`, and `PresShell::Destroy` sets that to nullptr (PresShell.cpp:886). So the PresShell had been destroyed.
what was invalid but not visible at the crash line: The receiver, a destroyed PresShell. `GetPrimaryFrameOfEventTarget` calls `content->GetPrimaryFrame(FlushType::Layout)`, which flushes and can run script or destroy the shell. After that flush, `GetOffsetCoords` uses `aPresContext->PresShell()` again without re-checking it.

## Where it should have been established
file: dom/events/Event.cpp
function: Event::GetOffsetCoords
line: 750
also touched: none
why it fails: `GetOffsetCoords` checks `aPresContext` and the frame, but it never re-validates the PresShell after the layout flush. The earlier null-check in `GetPrimaryFrameOfEventTarget` ran before the flush, and the PresShell can be destroyed during it. The code then uses `aPresContext->PresShell()` (lines 750 and 756) assuming it is alive. The debug assertion does not protect release builds.

## Explanation
`MouseEvent.offsetY` calls `GetOffsetCoords`. That calls `GetPrimaryFrameOfEventTarget`, which flushes layout and can destroy the PresShell, for example through script or frame destruction. Destruction nulls `mFrameConstructor`. `GetOffsetCoords` then dereferences `aPresContext->PresShell()->GetRootFrame()` at line 756, which reads through the null UniquePtr and crashes.

## Patch summary
After the flush, re-fetch the PresShell, return a zero point if it is null or destroying, and use that local for the root frame. Return zero if the root frame is null.

## Where the patch executes
It runs in `GetOffsetCoords` immediately after `GetPrimaryFrameOfEventTarget` returns. That is after the flush that can destroy the shell, and before the first `GetRootFrame()` call on the shell. So it runs in time.

## Why a fix at the crash site would not work
A check inside `PresShell::GetRootFrame` would still dereference a destroyed object's null member, and it would add a guard to a hot accessor. The stale PresShell has to be detected by the caller, which is the code that flushed.

## Confidence
medium. I did not confirm whether `nsPresContext::GetPresShell()` is nulled on destruction, so I also check `IsDestroying()`. I could not confirm that this flush path is the exact trigger.

## Edit
FILE: dom/events/Event.cpp
<<<<<<< SEARCH
  MOZ_ASSERT(aPresContext->PresShell()->GetRootFrame());
  const CSSDoublePoint clientCoords = GetClientCoords(
      aPresContext, aEvent, aWidgetRelativePoint, aDefaultClientPoint);
  nsPoint ptInAppUnits = CSSPixel::ToAppUnits(CSSPoint(
      static_cast<float>(clientCoords.x), static_cast<float>(clientCoords.y)));
  if (nsLayoutUtils::TransformPoint(
          RelativeTo{aPresContext->PresShell()->GetRootFrame()},
          RelativeTo{frame},
          ptInAppUnits) != nsLayoutUtils::TRANSFORM_SUCCEEDED) {
=======
  // The layout flush above may have destroyed the PresShell.
  PresShell* const presShell = aPresContext->GetPresShell();
  if (MOZ_UNLIKELY(!presShell || presShell->IsDestroying())) {
    return CSSDoublePoint();
  }
  nsIFrame* const rootFrame = presShell->GetRootFrame();
  if (MOZ_UNLIKELY(!rootFrame)) {
    return CSSDoublePoint();
  }
  const CSSDoublePoint clientCoords = GetClientCoords(
      aPresContext, aEvent, aWidgetRelativePoint, aDefaultClientPoint);
  nsPoint ptInAppUnits = CSSPixel::ToAppUnits(CSSPoint(
      static_cast<float>(clientCoords.x), static_cast<float>(clientCoords.y)));
  if (nsLayoutUtils::TransformPoint(
          RelativeTo{rootFrame}, RelativeTo{frame},
          ptInAppUnits) != nsLayoutUtils::TRANSFORM_SUCCEEDED) {
>>>>>>> REPLACE
