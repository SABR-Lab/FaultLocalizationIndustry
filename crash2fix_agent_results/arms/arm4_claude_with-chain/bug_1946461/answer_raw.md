## Anchoring frame
frame: #0
file:line: dom/events/Event.cpp:756
source line:           RelativeTo{aPresContext->PresShell()->GetRootFrame()},

## Violated condition
proposition: In `Event::GetOffsetCoords`, `aPresContext->PresShell()` is non-null with a live `mFrameConstructor` when `GetRootFrame()` is called at line 756. `GetPrimaryFrameOfEventTarget` calls `content->GetPrimaryFrame(FlushType::Layout)` at line 719. That flush can run script and destroy the PresShell, whose `mFrameConstructor` UniquePtr is then null.
reported failure: EXCEPTION_ACCESS_VIOLATION_READ in mozilla::PresShell::GetRootFrame
what the report's values imply: none given. The read faults inside `UniquePtr::get` and `operator->` on `mFrameConstructor`, which means the PresShell object exists but its frame constructor has been reset by `Destroy()`.
what was invalid but not visible at the crash line: The chain.md analysis picked `GetPrimaryFrameOfEventTarget` (line 720) as the anchor. That line only tests a local `frame`. The faulting inlined `GetRootFrame` is the one at the later use in `GetOffsetCoords`. The PresShell was fine when `GetOffsetCoords` began and was destroyed by the layout flush in the callee. The PresShell is reached through `aPresContext`, so it is not visible in the crashing function's own locals.

## Where it should have been established
file: dom/events/Event.cpp
function: Event::GetOffsetCoords
line: 750
also touched: none
why it fails: The only protection is the `MOZ_ASSERT` at line 750, which does not exist in release builds. It re-reads `aPresContext->PresShell()` after the flush without a null check. Line 756 then dereferences it. The PresShell may have been destroyed, or its root frame may be gone, because of the flush. Nothing re-validates the state after the flush.

## Explanation
`GetOffsetCoords` calls `GetPrimaryFrameOfEventTarget`, which flushes layout. The flush can run script or otherwise tear down the document's PresShell. After it, the code at lines 750 and 756 calls `aPresContext->PresShell()->GetRootFrame()` assuming the shell is alive. If it was destroyed, `mFrameConstructor` is null and `GetRootFrame` crashes on the UniquePtr dereference. `GetOffsetCoords` should re-fetch the shell after the flush and bail out if it is gone.

## Patch summary
After the flush, fetch the PresShell once with `GetPresShell()`, which may return null. Bail out with an empty point if the shell or its root frame is gone. Use the checked root frame for the transform instead of re-reading `PresShell()`.

## Where the patch executes
It runs right after `GetPrimaryFrameOfEventTarget` returns and before `GetClientCoords` and the transform. That is after the flush that can destroy the shell, and before the first dereference of the root frame. The check therefore sees the invalidated state, and it runs before the crashing call.

## Why a fix at the crash site would not work
`GetRootFrame` is a one-line accessor, and a guard inside it would read the already-null `mFrameConstructor`. The caller is where the shell's validity must be re-checked after the flush.

## Confidence
medium. I did not check whether `GetClientCoords` can itself invalidate the shell. The check is placed before it, and `GetClientCoords` is not expected to flush. I also did not confirm in the source that `Destroy()` nulls `mFrameConstructor`. I inferred it from the faulting UniquePtr read.

## Edit
FILE: dom/events/Event.cpp
<<<<<<< SEARCH
  MOZ_ASSERT(aPresContext->PresShell()->GetRootFrame());
  const CSSDoublePoint clientCoords = GetClientCoords(
=======
  // GetPrimaryFrameOfEventTarget() flushes layout, which may have destroyed
  // the PresShell.
  const PresShell* const presShell = aPresContext->GetPresShell();
  if (MOZ_UNLIKELY(!presShell)) {
    return CSSDoublePoint();
  }
  const nsIFrame* const rootFrame = presShell->GetRootFrame();
  if (MOZ_UNLIKELY(!rootFrame)) {
    return CSSDoublePoint();
  }
  const CSSDoublePoint clientCoords = GetClientCoords(
>>>>>>> REPLACE

FILE: dom/events/Event.cpp
<<<<<<< SEARCH
          RelativeTo{aPresContext->PresShell()->GetRootFrame()},
          RelativeTo{frame},
=======
          RelativeTo{rootFrame},
          RelativeTo{frame},
>>>>>>> REPLACE
