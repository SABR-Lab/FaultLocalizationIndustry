## Anchoring frame
frame: #1
file:line: layout/base/nsCSSFrameConstructor.cpp:8053
source line:   // frame class's Init() if the bits are belong to specific group.

## Violated condition
proposition: In nsCSSFrameConstructor::CreateContinuingFrame, `frameType = aFrame->Type()` is a LayoutFrameType that this function knows how to create a continuation for (i.e. execution does not reach the final `else { MOZ_CRASH("unexpected frame type"); }`).
reported failure: MOZ_CRASH("unexpected frame type")
what the report's values imply: no address/index/size values were provided; the report tells us we hit the `unexpected frame type` crash in CreateContinuingFrame, meaning `aFrame->Type()` was not any of the explicitly-handled LayoutFrameType cases.
what was invalid but not visible at the crash line: the specific `LayoutFrameType` value of `aFrame` (e.g. RubyBase / RubyText) that was passed into CreateContinuingFrame by the reflow code.

## Where it should have been established
file: layout/base/nsCSSFrameConstructor.cpp
function: nsCSSFrameConstructor::CreateContinuingFrame
line: 7934-8042 (frame-type dispatch)
why it fails: reflow can request continuations for additional splittable frame types (notably ruby leaf frames like LayoutFrameType::RubyBase and LayoutFrameType::RubyText, which are nsRubyContentFrame subclasses), but CreateContinuingFrame did not have cases to construct those continuation frames, so it fell into the default crash.

## Explanation
During block/column reflow, nsBlockFrame::CreateContinuationFor calls FrameConstructor::CreateContinuingFrame when a child frame is incomplete and needs a next-in-flow. CreateContinuingFrame switches on `aFrame->Type()` to decide which frame constructor to call. For ruby leaf frames (RubyBase/RubyText), that switch previously had no case, so the code reached the default `MOZ_CRASH("unexpected frame type")` and aborted.

## Patch summary
Teach nsCSSFrameConstructor::CreateContinuingFrame how to create continuations for LayoutFrameType::RubyBase and LayoutFrameType::RubyText by constructing nsRubyBaseFrame / nsRubyTextFrame and Init()ing them like other inline frames.

## Where the patch executes
The new code executes inside nsCSSFrameConstructor::CreateContinuingFrame before the point where the condition becomes false (the default MOZ_CRASH case). It runs as soon as `frameType` is computed, and handles the previously-unhandled frame types in time to avoid the crash.

## Why a fix at the crash site would not work
A guard at the crash site that merely avoids crashing (e.g. returning null) would leave reflow without the required continuation frame and likely corrupt the frame tree or trigger later asserts/crashes. The correct fix is to create the proper continuation frame type when asked.

## Plan history
Initial hypothesis (missing CreateContinuingFrame support for a splittable ruby leaf frame type) remained unchanged.
