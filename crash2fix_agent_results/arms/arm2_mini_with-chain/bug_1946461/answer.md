## Anchoring frame
frame: #0
file:line: dom/events/Event.cpp:720
source line:   if (MOZ_UNLIKELY(!frame)) {

## Violated condition
proposition: In mozilla::dom::Event::GetClientCoords, the PresShell returned by aPresContext->GetPresShell() has a non-null mFrameConstructor when presShell->GetRootFrame() is called.
reported failure: EXCEPTION_ACCESS_VIOLATION_READ
what the report's values imply: no address/value is given; the stack shows the fault during UniquePtr::operator-> used by PresShell::GetRootFrame(), consistent with mFrameConstructor being null or already cleared.
what was invalid but not visible at the crash line: presShell->mFrameConstructor (UniquePtr<nsCSSFrameConstructor>) was null even though `presShell` itself was non-null.

## Where it should have been established
file: dom/events/Event.cpp
function: mozilla::dom::Event::GetClientCoords
line: 692
why it fails: the function only checked `presShell` for null, but PresShell can be in teardown (mIsDestroying set) and/or have already cleared mFrameConstructor while the pres context can still return a PresShell pointer. In that state, calling GetRootFrame dereferences a null UniquePtr.

## Explanation
Event::GetOffsetCoords computes offset coordinates by first calling GetClientCoords. GetClientCoords fetches a PresShell from the pres context and then immediately calls presShell->GetRootFrame(). If the pres shell is being destroyed or its frame constructor has already been cleared, GetRootFrame dereferences mFrameConstructor and crashes.

## Patch summary
Add an early bailout in Event::GetClientCoords when the pres shell is destroying or has no frame constructor, returning (0,0) like the existing null-presShell/rootFrame cases.

## Where the patch executes
The new guard runs immediately after `aPresContext->GetPresShell()` and before the call to `presShell->GetRootFrame()`, i.e. before the condition becomes false is observed as a dereference crash.

## Why a fix at the crash site would not work
PresShell::GetRootFrame is an inline accessor that unconditionally dereferences mFrameConstructor; adding checks there would paper over broader misuse and would still leave other frame-constructor callers vulnerable. The appropriate place to validate the pres shell is at the call site that obtained it from nsPresContext.

## Plan history
Hypothesis did not change.
