## Anchoring frame
frame: #0
file:line: dom/media/webrtc/jsapi/RemoteTrackSource.cpp:54
source line:   if (mStream->mType == MediaSegment::VIDEO) {

## Violated condition
proposition: RemoteTrackSource::mStream is non-null at the point RemoteTrackSource::GetSettings reads mStream->mType.
reported failure: not stated
what the report's values imply: none given
what was invalid but not visible at the crash line: the implicit receiver state `this->mStream` (a RefPtr<SourceMediaTrack>) had become null before GetSettings() was called.

## Where it should have been established
file: dom/media/webrtc/jsapi/RemoteTrackSource.cpp
function: RemoteTrackSource::GetSettings
line: 54
why it fails: RemoteTrackSource::Destroy() clears mStream (and CC unlink clears mReceiver) without preventing subsequent JS calls into MediaStreamTrack::GetSettings(), so GetSettings() can run after teardown with mStream==nullptr (and/or mReceiver==nullptr).

## Explanation
RemoteTrackSource::Destroy() can run as part of cycle collection unlinking or destruction and sets mStream to nullptr (and also unlinks mReceiver). Later, script calls MediaStreamTrack.getSettings(), which forwards to the underlying source via GetSource().GetSettings(aResult). RemoteTrackSource::GetSettings() unconditionally dereferenced mStream (and mReceiver), so after teardown it could crash on a null pointer.

## Patch summary
Add a defensive early-return in RemoteTrackSource::GetSettings() when mStream or mReceiver has already been cleared.

## Where the patch executes
The new null checks run at the start of RemoteTrackSource::GetSettings(), before the dereference at the crash point (mStream->mType), so it executes while the condition can still be tested safely.

## Why a fix at the crash site would not work
A fix at the crash site is correct because the crash site is the first dereference of the invalid state; guarding there prevents the null dereference without requiring stronger lifetime guarantees across async teardown.

## Plan history
Hypothesis did not change.
