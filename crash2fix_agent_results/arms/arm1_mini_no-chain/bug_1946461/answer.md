## Anchoring frame
frame: #0
file:line: layout/base/PresShell.h:431
source line: nsIFrame* GetRootFrame() const { return mFrameConstructor->GetRootFrame(); }

## Violated condition
proposition: PresShell::mFrameConstructor is non-null at the point PresShell::GetRootFrame() dereferences it.
reported failure: EXCEPTION_ACCESS_VIOLATION_READ
what the report's values imply: The crash is a read access violation while executing UniquePtr code (mfbt/UniquePtr.h:282/287) and PresShell::GetRootFrame, consistent with dereferencing a null (or otherwise invalid) UniquePtr member.
what was invalid but not visible at the crash line: `this` (the PresShell*) was non-null but was in a shutdown/teardown state where `mFrameConstructor` had been cleared (PresShell::~PresShell sets `mFrameConstructor = nullptr`).

## Where it should have been established
file: dom/events/Event.cpp
function: mozilla::dom::Event::GetOffsetCoords
line: 750 (original code)
why it fails: GetOffsetCoords assumes `aPresContext->PresShell()->GetRootFrame()` is safe and asserts it, but in some teardown states `aPresContext` can still yield a PresShell pointer while that PresShell no longer has a frame constructor / root frame, so the call reaches PresShell::GetRootFrame and dereferences null.

## Explanation
While computing MouseEvent.offsetX/offsetY, Event::GetOffsetCoords obtains an nsPresContext and then calls into the associated PresShell to get the root frame for coordinate transformations. In the crashing cases the PresShell exists but has already been shut down enough that `mFrameConstructor` (and thus root frame access) is no longer valid. The unconditional call to `PresShell::GetRootFrame()` therefore dereferences a null UniquePtr and crashes.

## Patch summary
Make Event::GetOffsetCoords treat missing PresShell/root frame as a benign condition (returning default/empty coords) by checking `aPresContext->GetPresShell()` and `presShell->GetRootFrame()` before proceeding.

## Where the patch executes
The new guards run in Event::GetOffsetCoords before any call to `PresShell::GetRootFrame()` used by offset coordinate computation, i.e. before the point where the condition first becomes false for this code path, so it prevents the null dereference in time.

## Why a fix at the crash site would not work
Adding a null-check inside PresShell::GetRootFrame() would paper over an invariant violation broadly and change semantics for all callers; the immediate misuse is in Event::GetOffsetCoords assuming the shell/frame tree is available during teardown. Guarding at the call site avoids invoking GetRootFrame at all when the frame tree isn't usable.

## Plan history
Initial hypothesis (null mFrameConstructor during teardown) was unchanged.
