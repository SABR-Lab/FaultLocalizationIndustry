## Anchoring frame
frame: #1
file:line: layout/base/nsCSSFrameConstructor.cpp:8041
source line:     MOZ_CRASH("unexpected frame type");

## Violated condition
proposition: In nsCSSFrameConstructor::CreateContinuingFrame, the LayoutFrameType value returned by aFrame->Type() matches one of the explicitly-handled cases (so that newFrame is constructed) when CreateContinuingFrame is called from nsBlockFrame reflow.
reported failure: MOZ_CRASH("unexpected frame type")
what the report's values imply: no addresses/indices were provided; the crash is an explicit fatal assertion that the frame type was not one of the supported continuation types.
what was invalid but not visible at the crash line: the unexpected LayoutFrameType value (from aFrame->Type()) that fell through all preceding branches.

## Where it should have been established
file: layout/base/nsCSSFrameConstructor.cpp
function: nsCSSFrameConstructor::CreateContinuingFrame
line: 7923
why it fails: CreateContinuingFrame omits LayoutFrameType::TextInput (used by nsTextControlFrame/nsNumberControlFrame per FrameTypeList.h), so when block reflow needs to create a continuation for a text control frame it hits the MOZ_CRASH fallback.

## Explanation
During nsBlockFrame reflow, when a child block isn't fully complete, nsBlockFrame::CreateContinuationFor calls nsCSSFrameConstructor::CreateContinuingFrame(aFrame, this). CreateContinuingFrame selects a constructor based on aFrame->Type(). For a text control frame the type is LayoutFrameType::TextInput, but this function had no branch for that type, so it fell into the final else and executed MOZ_CRASH("unexpected frame type").

## Patch summary
Handle LayoutFrameType::TextInput in CreateContinuingFrame by constructing a new nsTextControlFrame and initializing it as the continuation.

## Where the patch executes
The added branch runs inside nsCSSFrameConstructor::CreateContinuingFrame before the final MOZ_CRASH fallback, i.e. at the point where the unexpected condition would otherwise be detected, while aFrame is still valid and before any continuation linkage is set up.

## Why a fix at the crash site would not work
The crash site is the fallback branch itself; removing/weakening it would only hide the problem and still leave CreateContinuingFrame unable to create the required continuation frame. The correct fix is to teach CreateContinuingFrame how to construct a continuation for the missing frame type.

## Plan history
Initial hypothesis (unsupported frame type requested for continuation) did not change; the concrete missing type addressed is LayoutFrameType::TextInput.
