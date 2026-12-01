## Anchoring frame
frame: #0
file:line: dom/media/webrtc/jsapi/RemoteTrackSource.cpp:54
source line:   if (mStream->mType == MediaSegment::VIDEO) {

## Violated condition
proposition: RemoteTrackSource::mStream is non-null at entry to RemoteTrackSource::GetSettings() when it evaluates `mStream->mType`.
reported failure: not stated (report shows a truncated fragment: `) /js/src/vm/Interpreter.cpp:597:12`)
what the report's values imply: none given
what was invalid but not visible at the crash line: RemoteTrackSource::mStream had been cleared to nullptr by RemoteTrackSource::Destroy(), even though JS still invoked MediaStreamTrack.getSettings().

## Where it should have been established
file: dom/media/webrtc/jsapi/RemoteTrackSource.cpp
function: RemoteTrackSource::Destroy
line: 41
why it fails: Destroy() sets `mStream = nullptr` but does not prevent later calls into GetSettings() on the still-alive RemoteTrackSource (held by the MediaStreamTrack / JS), so the invariant “mStream is non-null when GetSettings runs” is not maintained.

## Explanation
RTCRtpReceiver::Shutdown() calls `mTrackSource->Destroy()`, which ends/destroys the SourceMediaTrack and then sets `RemoteTrackSource::mStream` to nullptr. The RemoteTrackSource object can still be referenced by the MediaStreamTrack exposed to JS, so a later call to `MediaStreamTrack::GetSettings()` reaches `RemoteTrackSource::GetSettings()`. GetSettings immediately dereferences `mStream->mType`, crashing when `mStream` has been nulled during shutdown.

## Patch summary
Add an early return in RemoteTrackSource::GetSettings when `mStream` is null, and also tolerate `mReceiver` being null before calling `ReceivingSize()`.

## Where the patch executes
The new checks run at the start of RemoteTrackSource::GetSettings(), before the first dereference of `mStream` at the crashing line, so they execute while the state is still checkable and prevent the null dereference.

## Why a fix at the crash site would not work
a fix at the crash site is correct because the crash site is the first dereference of the invalid state; guarding there is the earliest possible point to avoid the null access given Destroy() intentionally clears mStream.

## Plan history
Hypothesis unchanged.
